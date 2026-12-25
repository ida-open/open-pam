# Spezifikation — Open PAM

**Bezug zum Lastenheft:** Diese Spezifikation präzisiert die in
`spec/lastenheft.md` formulierten Anforderungen (`LH-*`-IDs). Bei
Konflikt gewinnt das Lastenheft — präzisieren ja, erweitern nie.

**Rolle:** Technik-Stratum — fortschreibbar ohne Change Request; eine ADR darf
sie schärfen, das Lastenheft nicht. Regeln: Baseline-Regelwerk
`modul-03-spec.md` §Ziel-Form: Spezifikation.

**Fremde Kennungen** wie `open-iam:SPEC-675` folgen `harness/conventions.md` §Fremde Kennungen; ihr Stand steht in
`SPEC-017`.

---

## 1. Algorithmen und Datenflüsse

Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.

### LH-FA-01.a — Ressourcen, Konten und Subjekte

Welche Ressourcen und Subjekte PAM kennt, wie es sie eindeutig zuordnet und was gilt, wenn das nicht mehr stimmt.

**Begriffe und wo sie stehen:**

| Begriff | In PAM |
|---|---|
| Person, technischer Dienst | `SubjectRef` (`SPEC-089`); PAM führt keine eigenen Identitäten |
| Gruppe von Personen | allein eine Kennung der Anwendung (`SPEC-091`) |
| Privilegierte Ressource, privilegiertes Konto | registrierte Ressource (`SPEC-136`), im Ziel durch `ResourceRef` bezeichnet |
| Gruppe von Ressourcen | die Klasse einer Bindung oder eine Aufzählung (`ResourceSelector`, `SPEC-087`) |
| Privileg | benanntes Recht an einer Stelle (`ConveyedRight`, `SPEC-088`); beobachtet `EffectiveRight` mit Weg, Umfang und Zeitpunkt (`SPEC-123`) |
| Vorgabe, Antrag, Berechtigung | `SPEC-087`, `SPEC-089`, `SPEC-090` |
| Sitzung | `SPEC-067` |
| Vorgabe für Credentials, Lease | `SPEC-044`, `SPEC-053`, `SPEC-054` |
| Zielsystem, Zielbindung | `SPEC-005`, `SPEC-006` |

**Grundsätze:**

- **Der Name genügt nie.** Maßgeblich ist die stabile Kennung im Ziel. Fachliche und externe Kennung bleiben getrennt.
- **Mehrdeutig heißt kein Zugang.** PAM wählt nie selbst eine von mehreren Möglichkeiten.
- **Registrieren gibt keinen Zugang.** Dafür braucht es Vorgabe, Abbildung und Grant (LH-FA-02.a).
- **Ein Geheimnis ist kein Merkmal.** Eine Ressource trägt höchstens eine Referenz auf ihr verwaltetes Credential
  (`SPEC-051`).

**Registrieren:** Nennt eine Vorgabe, Abbildung, Regel oder ein Antrag eine Ressource als `ResourceRef` oder
`resourceKey`, muss sie registriert sein (`RESOURCE_NOT_REGISTERED`). Zwei Fälle sind ausgenommen:

- **Noch anzulegen:** Eine Ressource, die PAM über die BLF erst anlegen soll, darf schon genannt sein; wer freigibt,
  sieht, dass sie noch nicht besteht. PAM registriert sie nach verifizierter Anlage, und erst danach gilt der Grant als
  bereit.
- **Keine Ressource von PAM:** Rollen eines Credential-Dienstes, Zielkonten nur mit Namen (`SPEC-065`) und technische
  Rollen in `target` (`SPEC-088`), die PAM nicht als Ressource führt, brauchen keine Registrierung. Ihre Regeln zeigen
  das beim Freigeben. Eine dynamische Ausgabe misst PAM an der Umgebung (`SPEC-002`), nicht an einer Kennung.

Eine berechtigte Person nennt Bindung, Klasse, Schlüssel und Art. **Schritte:**

1. PAM prüft, dass die Bindung `ACTIVE` ist und ihr Bereich und die Klasse die Ressource umfassen.
2. PAM liest die stabile Kennung: bei einer Ressource, die die BLF führt, aus deren Bestand, sonst über die
   Vorschauabfrage (`SPEC-036`), die Rechteabfrage (`SPEC-123`, nur für Klassen in `stableAccountKeys`) oder `identify`
   (`SPEC-043`), je nachdem, was der Adapter anbietet.
3. Findet es mehrere Objekte oder trägt eine andere nicht beendete Registrierung derselben Bindung und Klasse schon
   diese Kennung, weist es ab (`RESOURCE_IDENTITY_AMBIGUOUS`). Auch jedes andere gescheiterte Lesen weist die
   Registrierung ab, mit dessen Code; sie ist zu wiederholen.
4. PAM hält die Registrierung mit fachlicher Kennung, externer Kennung und Zeitpunkt des Lesens fest.

- Legt PAM eine Ressource selbst an, übernimmt es sie (LH-FA-18.a) oder nimmt es ein Konto auf (LH-FA-07.a), registriert
  es sie dabei selbst. Eine Vorgabe für eine ganze Klasse erfasst jede registrierte Ressource darin.
- Registrieren ist weder Übernahme noch Eigentumsnachweis: PAM schreibt an der Ressource erst nach LH-FA-18.a, und
  fremde Rechte an ihr bleiben Befunde (LH-FA-14.a).
- **Kennung nie lesbar:** Bietet der Adapter für die Klasse keinen Weg zum Lesen an, ist die Registrierung zulässig und
  trägt `UNVERIFIED`. An ihr schreibt PAM nicht (`RESOURCE_IDENTITY_UNVERIFIED`). Für ein Credential zählt das Konto, zu
  dem es gehört: Ist dieses `UNVERIFIED`, gibt PAM es nicht heraus, weil es das Credential danach nicht wechseln könnte,
  und möglich ist allein eine vermittelte Sitzung mit einem Credential, das PAM nicht verwaltet. Ist das Konto belegt
  und nur die Ressource des Grants `UNVERIFIED`, etwa ein Server, sind Herausgabe, Wechsel und Sitzung zulässig. Wer
  Vorgabe, Abbildung, Regel oder Antrag freigibt, sieht das. Kann ein Adapter die Kennung später lesen, hält PAM die
  erste gelungene Lesung wie beim Registrieren fest und zeigt sie an.

**Prüfen:** PAM vergleicht nur Lesungen derselben Quelle; wechselt sie, liest es unmittelbar vorher mit der alten und
danach mit der neuen. Ist die alte nicht mehr lesbar, gilt die Kennung als geändert. PAM liest die Kennung jeder
registrierten Ressource, die nicht `UNVERIFIED` ist, vor jeder Freigabe eines Grants, vor seinem Beginn und mindestens
einmal je `maxEnvironmentAge` (`SPEC-018`) neu. Kann es sie vorübergehend nicht lesen, entsteht nichts Neues, das sie
braucht; Bestehendes bleibt, und PAM eskaliert.

**Kennung geändert:** Trägt die Ressource unter ihrem Schlüssel eine andere Kennung, kann sie eine andere sein. PAM
setzt sie auf `CHANGED` (`RESOURCE_IDENTITY_CHANGED`):

- Nichts Neues entsteht, PAM schreibt nichts Erweiterndes, und offene Anträge für sie werden `STALE`. Laufende Grants
  und Sitzungen bleiben bis zu ihrem Ende, denn ihr Zugang kann an der alten oder neuen Ressource bestehen; jeder ist
  mit sofortiger Eskalation angezeigt, und wer berechtigt ist, kann ihn widerrufen. Sitzungen und Leases zu beenden
  bleibt möglich; für Entzüge und Wechsel am Konto gelten die nächsten Abschnitte.
- Für eine Ressource, die die BLF führt, gilt „Ersetzte Ressource“ oder „Verlorene Kennung“ (LH-FA-18.a), für ein
  verwaltetes Credential „Aufnahme eines Kontos“ (LH-FA-07.a). Geben dabei zwei Personen eine Übernahme oder eine
  Fassung der Regel frei, die die neue Kennung zeigt, zählt das zugleich hier als Bestätigung, dass es dieselbe
  Ressource ist, aber nur für Personen, die nicht begünstigt sind und dabei alles gesehen haben, was dieser Abschnitt
  verlangt. War die vorlegende oder antragstellende Person begünstigt, entscheidet zusätzlich eine weitere, nicht
  begünstigte, und zwar vorher: Ohne ihre Entscheidung nimmt PAM die Freigabe der Übernahme oder der Regelfassung nicht
  an. Ohne Bedarf oder ohne beides entscheiden zwei verschiedene, nicht begünstigte Personen eigens über die neue
  Kennung; beide sehen alte und neue und jede Vorgabe, Regel und jeden Grant dazu.
- Mit der Bestätigung gilt die Registrierung unter derselben fachlichen Kennung weiter. Stellen sie fest, dass es eine
  andere Ressource ist, endet die Registrierung, und ihre Grants enden mit ihr (`REASSESSED`).
- Ist das Objekt gar nicht mehr vorhanden, ist sie `ABSENT`; es gilt dasselbe, und Entzüge richten sich nach LH-FA-10.a.
- **Von PAM gelöscht:** Hat PAM die Ressource nach dem letzten Bedarf selbst gelöscht und das nachgelesen, endet die
  Registrierung ohne Eskalation und ohne Entscheidung. Legt PAM sie neu an, ist das eine neue Registrierung mit
  derselben fachlichen Kennung.
- **Wieder die alte:** Zeigt die Ressource wieder genau die registrierte Kennung und vergibt das Ziel diese selbst
  (`targetIssuedIdentities`, `SPEC-001`), setzt PAM sie auf `VERIFIED` und meldet es. Steht die Kennung in einem
  änderbaren Feld, gilt das erst, wenn sie nach „Verlorene Kennung“ wieder eingetragen ist und die BLF die Ressource
  wieder als eigene zeigt, sonst nach einer Entscheidung durch zwei Personen.

**Dieselbe Ressource an mehreren Zielen:** Erreicht PAM ein System über zwei Bindungen, etwa über zwei Produkte, ordnet
eine berechtigte Person beide Registrierungen derselben fachlichen Kennung zu (`assetId`). Bedeutung und Kennung bleiben
gleich, die externen Kennungen bleiben je Bindung getrennt. PAM zeigt bei Vorgabe, Antrag, Zugangssperre und
Überprüfung, was für die anderen gilt; Rechte, Vorgaben und Sperren gehen nicht von selbst über. Wer sperrt, kann alle
in einem Schritt sperren.

**Subjekte:** Wer handelt, sagt allein der authentisierte Kontext, den die Anwendung übergibt (`SPEC-135`). Eine Kennung
aus dem Inhalt eines Aufrufs belegt nichts.

- Nennt ein Aufruf eine andere Person als Empfänger, gilt LH-FA-03.a; Herausgabe und Sitzung fordert nur der Empfänger
  selbst an (LH-FA-06.a, LH-FA-08.a). Ist der Kontext unvollständig, abgelaufen oder ungültig, ist das
  `SUBJECT_PROOF_INVALID`; passt ein gültiger nicht zum Empfänger des Grants, gilt der Code des jeweiligen Abschnitts.
  In beiden Fällen ruft PAM kein Ziel auf.
- Jeder Vorgang bindet Mandant, Subjekt, Grant und Zielkonto. Ein Kontext gilt nicht für einen anderen Mandanten.
- **Technischer Dienst,** der Empfänger ist oder für sich etwas anfordert: Er braucht einen geprüften Nachweis mit
  festem Ende (`proof`). Ohne ihn, nach seinem Ende oder mit einem Verfahren, das die Vorgabe nicht zulässt, lehnt PAM
  ab. Belegt der Nachweis keinen Besitz eines Schlüssels (`BEARER`), zeigt PAM das der Person, die Vorgabe oder Regel
  freigibt.
- **Die Anwendung selbst** handelt unter genau einer technischen Identität, die die Komposition nennt. Mit ihr sind auch
  ohne `proof` allein die Aufrufe zulässig, die ein Abschnitt der Anwendung ausdrücklich zuweist, etwa eine
  Zugangssperre zu setzen (LH-FA-10.a); keiner davon gibt Zugang.
- **Konten im Ziel:** Welche einem Subjekt gehören, sagt `SPEC-122`; mehrdeutig heißt auch dort kein Grant (LH-FA-05.a).

**Registrierung beenden:** Eine berechtigte Person beendet sie, wenn keine geltende Vorgabe, Abbildung oder Regel sie
einzeln nennt und kein Grant, kein Entzug, keine Exposition und kein Vorgang für sie offen ist. Sonst weist PAM ab und
nennt, was hindert. Die fachliche Kennung wird nie an eine andere Ressource vergeben.

**Nachfolge, Restore:** Bei der Nachfolge einer Bindung (LH-FA-18.b) behalten Registrierungen ihre fachliche Kennung;
Bindung, Klasse, Schlüssel und externe Kennung übersetzt PAM mit und liest die Kennung vorher am neuen Adapter. Nach
einem Restore liest PAM jede Kennung neu, bevor es etwas freigibt.

**Personen:** Jede Handlung verlangt eine eigene Berechtigung.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Registrieren, einer fachlichen Kennung zuordnen | eine | zulässig |
| Zuordnung zu einer fachlichen Kennung lösen | eine | zulässig |
| Geänderte Kennung bestätigen oder als andere Ressource feststellen | zwei verschiedene | ausgeschlossen |
| Registrierung beenden | eine | zulässig |

**Audit:** PAM hält jedes Registrieren, Zuordnen, Ändern und Beenden, jede abweichende Kennung, jede Entscheidung dazu
und jeden abgewiesenen Nachweis fest, nie den Nachweis selbst.

### LH-FA-02.a — Zugriffsvorgabe und Grant

Wie PAM festlegt, wer welchen privilegierten Zugriff beantragen darf, und was ein Grant enthält. Eine
**Zugriffsvorgabe** (`SPEC-087`) erlaubt, einen Zugriff zu beantragen; sie gibt selbst keinen. Ein **Grant**
(`SPEC-090`) ist die genehmigte Berechtigung genau eines Empfängers. Eine **Abbildung** (`SPEC-088`) übersetzt ihn in
Rechte, Herausgaben und Sitzungen an Bindungen.

**Grundsätze:**

- **Was keine Vorgabe erlaubt, ist abgelehnt.** Es gibt keine Regel, die stillschweigend etwas zulässt.
- **Jeder Grant hat ein Ende.** Sein Fenster hat einen festen Beginn und ein festes Ende, höchstens `maxDuration` der
  Vorgabe. Unbefristete Grants gibt es nicht.
- **Ein Grant gilt für eine Person oder einen Workload.** Eine Vorgabe darf Gruppen nennen, ein Grant nie.
- **Genehmigt ist nicht bereitgestellt.** Der Grant belegt weder, dass das Recht im Ziel besteht, noch dass es wirkt.
  Bereit ist er erst, wenn jeder Teil seiner Abbildung bestätigt ist (LH-FA-11).
- **Nur Daten.** Vorgaben, Abbildungen, Regeln und Überprüfungspläne bestehen aus typisierten Feldern. Skripte,
  Ausdrücke und unbekannte Felder weist PAM ab (LH-QA-01).

**Vorgabe und Abbildung freigeben:** Beides verlangt je zwei verschiedene Personen: Eine legt vor, eine andere gibt
frei. Die freigebende gehört nicht zu den Empfängern, auch nicht über eine Gruppe oder einen ihr zugeordneten Workload;
bei einer Abbildung zählen die Empfänger jeder geltenden Vorgabe, die deren Ressourcen trifft. Sie hat keinen offenen
Antrag unter der Vorgabe und ist an keiner erfassten Ressource begünstigt („Fehlen im Ziel feststellen“, LH-FA-18.a);
sonst ist das `FOUR_EYES_VIOLATION`. Ist ihre Mitgliedschaft in einer genannten Gruppe nicht lesbar, lehnt PAM das
Freigeben ab (`GROUP_MEMBERSHIP_UNREADABLE`). Sie sieht vorher:

- jede andere Vorgabe, die dieselben Empfänger, Ressourcen und Operationen trifft, und was zusammen gilt;
- bei einer Abbildung jede Vorgabe für ein Konto, eine Rolle oder eine Ressource, die einer ihrer Teile nennt;
- ob jede Bedingung an den Bindungen der Abbildung durchsetzbar ist (LH-FA-18.a, Schritt 7);
- welche bestehenden Grants durch die Änderung enden;
- ausdrücklich, wenn die Vorgabe Anträge ohne Genehmigung zulässt, samt Begründung.

**Gegenseitige Freigabe:** Wer Empfänger einer geltenden Vorgabe ist, gibt keine Vorgabe frei, die mindestens eine
gleiche Ressource erfasst und zu deren Empfängern die Person gehört, die jene freigegeben hat, wenn eine der beiden
Vorgaben keine Genehmigung verlangt (`FOUR_EYES_VIOLATION`). Prüfung und Freigabe sind je Ressource eine unteilbare
Einheit; von zwei gleichzeitigen Freigaben sieht die zweite die erste. Empfänger ist jeweils auch, wer es über eine
Gruppe oder einen zugeordneten Workload ist. Lässt sich das für eine der beiden Personen nicht feststellen, lehnt PAM
ab.

**Zurückziehen:** Eine Abbildung zieht eine Person allein zurück, auch eine begünstigte. Für eine Vorgabe gilt das nur,
wenn es allein einschränkt. Trifft danach noch eine andere geltende Vorgabe eine ihrer Ressourcen mit einer ihrer
Operationen, kann der Schutz sinken: Dann sind zwei Personen nötig wie beim Freigeben, außer die Empfänger beider
Vorgaben sind sicher verschieden. Lässt sich das wegen einer Gruppe nicht feststellen, sind es ebenfalls zwei. PAM zeigt
vorher, welche Grants enden und was danach noch gilt. Auch das Zurückziehen ist je Ressource mit jeder Freigabe eine
unteilbare Einheit: Was zuerst festgeschrieben ist, zählt für das andere.

**Mehrere Vorgaben:** Eine geltende Vorgabe **trifft zu**, wenn sie den Empfänger und mindestens eine der Ressourcen mit
mindestens einer der Operationen nennt. Fenster, Weg des Zugangs, Zweck und Bedingungen entscheiden nicht darüber; an
sie muss sich der Antrag halten. So verdrängt weder eine zusätzliche Ressource noch ein längeres Fenster eine strenge
Vorgabe. Mindestens eine zutreffende deckt den ganzen Antrag.

Treffen mehrere zu, gelten alle zugleich: die kürzeste Dauer, jede Bedingung, der Zweck muss in jeder zulässig sein, die
Anmeldung erfüllt die Liste jeder einzelnen, der Weg des Zugangs ist in jeder erlaubt, und die Genehmigungen jeder
einzelnen sind nötig; eine Genehmigung zählt für jede Vorgabe, die diese Person zulässt. Lassen sie sich nicht zugleich
erfüllen, etwa weil sie verschiedene Wege des Zugangs verlangen, ist das `ACCESS_POLICY_CONFLICT`. PAM meldet den
Konflikt schon beim Freigeben, nimmt keinen betroffenen Antrag an und gibt keinen betroffenen Grant neu frei.
Schutzmaßnahmen laufen weiter.

**Abbildung:** Sie nennt je Ressource und Operation die Teile, die der Grant braucht, und je Bedingung die Bindung, die
sie durchsetzt.

- Verschafft eine technische Rolle mehr, als der Grant erfasst, weist PAM die Abbildung ab (`GRANT_MAPPING_TOO_BROAD`),
  außer die Begrenzung ist an der Bindung nachgewiesen (`OPERATION_RESTRICTION`). Das gilt auch für eine Rolle, die sich
  selbst weitere Rechte geben kann (LH-FA-05).
- Sie nennt die Wege des Zugangs, für die sie gilt. Für einen Antrag gilt sie nur, wenn diese Menge gleich der des
  Antrags ist; eine mit weiteren Wegen deckt ihn nicht. Ein Teil `RELEASE` oder `SESSION` ist nur zulässig, wenn sein
  Weg darin steht. Ein Teil `PROVISIONED` darf als Voraussetzung dabei sein; wer genehmigt, sieht ihn. Ein Grant, der
  eine Sitzung und ein Credential braucht, nennt beide Wege.
- Der Grant hält Fassung, Konten und Rollen fest, mit denen er genehmigt wurde. Wer eine neue Fassung freigibt,
  entscheidet, ob die bisherige `SUPERSEDED` wird und für bestehende Grants weiter gilt oder `RETIRED` wird und sie
  beendet, und sieht die betroffenen Grants. In beiden Fällen bewertet PAM diese neu.

**Gruppen:** Gruppen enthalten hier nur Personen; Workloads nennt eine Vorgabe einzeln. Die Mitgliedschaft liest PAM
über die Anwendung (`SPEC-091`), beim Antrag, bei jeder Genehmigung, beim Beginn des Grants und danach mindestens einmal
je `maxEnvironmentAge` (`SPEC-018`). Ist sie nicht lesbar, entsteht kein neuer Grant (`GROUP_MEMBERSHIP_UNREADABLE`);
begonnene laufen bis zu ihrem Ende weiter, und PAM eskaliert.

**Beginn:** Ein Grant in `SCHEDULED` wird erst `ACTIVE`, wenn das Fenster beginnt und alle Prüfungen bestehen. Lässt
sich eine nicht feststellen oder besteht ein vorübergehendes Hindernis nach „Neubewertung“, etwa eine Freigabesperre,
oder ein unvereinbarer Bedarf (LH-FA-11.a), wartet er, und PAM wiederholt sie. Jede andere nicht bestandene Prüfung
beendet ihn. Sein Ende verschiebt sich nicht; danach ist er `ENDED` mit `EXPIRED`.

**Neubewertung:** PAM prüft einen Grant neu, sobald sich eine Vorgabe, eine Abbildung oder die Mitgliedschaft ändert,
sein Empfänger nicht mehr besteht oder eine Bindung neu freigegeben wird. Er bleibt nur, wenn er mit seinen vorhandenen
Genehmigungen auch jetzt so entstehen dürfte. Sonst endet er, und PAM entzieht den Zugang (LH-FA-10). Er wird nie
stillschweigend verkleinert oder erweitert. **Grenze:** Dass eine Person nicht mehr besteht, erfährt PAM nur, wenn die
Anwendung es meldet; ohne Meldung laufen ihre Grants bis zu ihrem Ende. Ruht eine Vorgabe oder Abbildung nach einer
Überprüfung, gilt LH-FA-15.a, „Ruhen“.

- Es zählen Vorgaben, Mitgliedschaft und Bestehen des Empfängers, die Zuordnung seiner Konten (LH-FA-05.a),
  Genehmigungen, Abbildung und die Prüfung nach LH-FA-18.a, Schritt 6. Dass Beginn und Genehmigung zurückliegen, zählt
  nicht.
- Eine Genehmigung misst PAM an den jetzt geltenden Vorgaben, die genehmigende Person aber nach dem Stand ihrer
  Entscheidung. Verliert sie später ihre Berechtigung oder wird sie begünstigt, endet dadurch kein Grant. PAM zeigt die
  Grants, die sie genehmigt hat, und wer berechtigt ist, kann sie widerrufen.
- Eine `SUPERSEDED` Abbildung ist dabei zulässig, solange ihre Bedingungen durchsetzbar sind. Reicht eine ihrer Rollen
  im Ziel inzwischen weiter, gilt „Erweiterte Rolle“ (LH-FA-05.a).
- Vorübergehende Hindernisse beenden keinen Grant: Freigabesperren, fehlende Lesungen, unvollständige Betriebsgrenzen,
  unklare Zeit, ein Ausfall des Audits, ohne `RIGHTS_BOUNDED` eine im Ziel erweiterte Rolle (LH-FA-05.a) oder eine
  geänderte Kennung, über die noch nicht entschieden ist (LH-FA-01.a). Was nicht feststellbar ist, holt PAM nach. Was
  bei einer Freigabesperre oder einer nicht mehr durchgesetzten Bedingung mit einem begonnenen Grant geschieht, bestimmt
  allein die Entzugsvorgabe (LH-FA-10.a).
- Bei einem Notfall-Grant zählen nur die Zuordnung seiner Konten, die Abbildung und die Prüfung nach Schritt 6, nicht
  der Stand der Notfallregel (LH-FA-09.a, „Beenden“).

**Nachfolge einer Bindung:** Vorgaben und Abbildungen, die die alte Bindung nennen, übersetzt PAM im Übergang
(LH-FA-18.b) nach derselben Zuordnung der Klassen, Schlüssel und Rechtenamen wie die Grants, als neue Fassungen.
Übersetzt wird jede geltende Fassung und jede, an der ein nicht beendeter Grant hängt, in ihrem Zustand; die Grants
verweisen danach auf die übersetzte. Die alten sind `RETIRED`, was keinen Grant beendet, ebenso nur vorgelegte Fassungen
für die alte Bindung; sie sind neu vorzulegen. Empfänger, Umfang, Bedingungen, Genehmigungen und `approvedBy` bleiben
dabei gleich. Wer die Nachfolge freigibt, sieht die Übersetzung und gibt sie mit frei; wer das darf, richtet sich allein
nach der Nachfolge. Offene Anträge werden `STALE`.

- Beendete Grants, die noch zu einer Kette zählen können, ordnet PAM ebenfalls den neuen Ressourcen zu; ihre Fassungen
  von Vorgaben und Abbildungen übersetzt es nicht. Die gemeinsame Höchstdauer (LH-FA-03.a) beginnt durch eine Nachfolge
  nicht von vorn.
- PAM prüft jede übersetzte Abbildung vorher am neuen Adapter. Verschafft eine Rolle dort mehr
  (`GRANT_MAPPING_TOO_BROAD`), ist die Nachfolge erst freigebbar, wenn die Rolle berichtigt oder die Abbildung
  zurückgezogen ist.
- Herausgabe-, Sitzungs- und Notfallregeln übersetzt PAM nicht. Grants laufen weiter, neue Herausgaben und Sitzungen
  brauchen aber Regeln für die neue Bindung. PAM zeigt beim Vorlegen, welche fehlen.

**Notfall:** Ein Notfall-Grant beruht auf seiner Notfallregel (LH-FA-09.a), nicht auf einer Zugriffsvorgabe. Diese
gelten für ihn nicht; wer die Notfallregel freigibt, sieht aber die Vorgaben für dasselbe Ziel.

**Restore:** Eine nach der Sicherung zurückgezogene oder verschärfte Vorgabe oder Abbildung würde wieder gelten. Deshalb
nimmt PAM in einem wiederhergestellten Mandanten (LH-FA-18.a, „Restore“) unter jeder Vorgabe und Abbildung erst Anträge
an, wenn äußere Nachweise ihre Fassung belegen und zeigen, dass für ihre Empfänger und Ressourcen keine weitere Vorgabe
fehlt. Fehlt der Beleg, geben zwei Personen sie neu frei; PAM zeigt ihnen, dass strengere Vorgaben fehlen können. Für
bestehende Grants gilt LH-FA-18.a, „Restore“.

### LH-FA-03.a — Antrag, Genehmigung und Widerruf

Der Weg vom Antrag bis zum Ende eines Grants. Ein **Antrag** (`SPEC-089`) nennt Empfänger, Ressourcen, Operationen, Wege
des Zugangs, Bedingungen, Zweck, Begründung und Fenster. PAM genehmigt nichts selbst und schreibt keinen Ablauf vor, der
über die Vorgabe hinausgeht; Formulare und Zustellung liegen bei der Anwendung.

**Schritte:**

1. **Beantragen.** Eine Person stellt den Antrag für sich, für eine andere Person oder für einen Workload, dem sie
   zugeordnet ist (`SPEC-063`). Stellt sie ihn für eine andere Person, meldet PAM dieser den Antrag sofort, und sie kann
   ihn jederzeit zurückziehen. Solange er offen ist, gilt der Empfänger als begünstigt; weist PAM deshalb eine seiner
   Handlungen ab, nennt es den Antrag als Grund. Hat eine Person einen Antrag zurückgezogen, den eine andere für sie
   gestellt hat, nimmt PAM von dieser anderen für dieselbe Ressource erst wieder einen an, wenn der Empfänger zugestimmt
   hat (`ACCESS_REQUEST_DENIED`). Er stimmt vorher selbst in seinem authentisierten Kontext zu; PAM hält das
   eigenständig fest (`RequestConsent`), und es gilt für genau einen Antrag. Eine schon bekannte `requestId` liefert nur
   den Stand; weicht der Inhalt ab, weist PAM ab.
2. **Prüfen.** Schlägt eine Prüfung fehl, entsteht kein offener Antrag, und PAM hält die Abweisung fest:
   - Mindestens eine zutreffende Vorgabe deckt den ganzen Antrag, er hält jede zutreffende ein, und kein Konflikt
     besteht (`ACCESS_REQUEST_DENIED`, `ACCESS_POLICY_CONFLICT`).
   - Zweck und Anmeldung der beantragenden Person genügen der Vorgabe (`ACCESS_REQUEST_DENIED`).
   - Eine freigegebene Abbildung deckt den Antrag, und jede Bedingung ist durchsetzbar (`GRANT_CONDITION_NOT_ENFORCED`).
     Einen Antrag, der nur mit abgeschwächten Bedingungen möglich wäre, nimmt PAM nicht an.
3. **Genehmigen.** Jede genehmigende Person sieht den ganzen Antrag, die geltenden Vorgaben, die Rechte, Konten und
   Rollen aus der Abbildung samt den Vorgaben, die für diese Konten und Rollen gelten, bestehende Grants des Empfängers
   an denselben Ressourcen, frühere Ablehnungen, was die Prüfung seiner effektiven Rechte ergab (LH-FA-05.a) und wie alt
   der Bestand ist. Ihre Entscheidung bindet den Digest des Antrags, der auch die Fassungen von Vorgaben und Abbildung
   enthält.
4. **Entstehen.** Mit der letzten nötigen Genehmigung wiederholt PAM alle Prüfungen, auch die Zulässigkeit jeder
   bisherigen Genehmigung, und hält Grant und Audit-Ereignis in derselben unteilbaren Einheit fest. Lässt sich das
   Ereignis nicht dauerhaft sichern, entsteht kein Grant (LH-FA-16).
5. **Bereitstellen.** Ab dem Beginn des Fensters stellt PAM bereit und prüft jeden Teil (LH-FA-04, LH-FA-11). Eine späte
   Genehmigung oder Bereitstellung verschiebt das Ende nicht.

**Wer genehmigen darf:** Die Vorgabe nennt die Personen oder Gruppen und die Zahl der nötigen Genehmigungen. Alle
genehmigenden Personen sind verschieden. Ausgeschlossen ist, wer durch den Antrag begünstigt ist oder ihn gestellt hat:
der Empfänger, bei einem Workload jede ihm zugeordnete Person, die beantragende Person und jede Person, die im Kontext
des Antrags oder einer Entscheidung als deren Vertretung oder als von ihnen vertreten genannt ist. Das ist sonst
`FOUR_EYES_VIOLATION`. Wer selbst einen anderen Grant an der Ressource hat, darf genehmigen. Schließt die Vorgabe das
mit `excludeHolders` aus, ist jede Person ausgeschlossen, die dort nach „Fehlen im Ziel feststellen“ (LH-FA-18.a)
begünstigt ist, auch durch einen offenen Antrag, einen nicht bestätigten Entzug oder einen Workload.

**Vertretung:** PAM führt keine eigenen Vertretungen. Nennt die Anwendung im authentisierten Kontext eine vertretene
Person (`representedPersonId`), gilt jeder Ausschluss für beide, und die vertretene muss genehmigen dürfen. Eine
genannte Vertretung hilft so nie, den eigenen Antrag zu genehmigen. **Grenze:** Nennt die Anwendung eine Vertretung
nicht, erkennt PAM sie nicht. Lässt die Vorgabe Vertretung nicht zu, zählt die Genehmigung nicht
(`ACCESS_REQUEST_DENIED`). Beide zusammen zählen als eine Person.

**Ohne Genehmigung:** Eine Vorgabe darf null Genehmigungen verlangen, nur mit Begründung (`noApprovalReason`). Der
Antrag durchläuft dann alle übrigen Schritte, und der Grant nennt die Vorgabe als Grundlage.

**Fristen und Änderungen:**

- Ein Antrag ohne abschließende Entscheidung verfällt nach `decideWithin` der Vorgabe, spätestens am Ende seines
  Fensters. Schweigen ist nie eine Genehmigung.
- Eine Ablehnung genügt und beendet den Antrag.
- Ein Antrag wird nicht geändert. Ein anderer Umfang, ein anderer Empfänger oder ein anderes Fenster ist ein neuer
  Antrag mit neuen Genehmigungen.
- Ändert sich eine Vorgabe oder Abbildung, solange er offen ist, ist er `STALE` (`ACCESS_REQUEST_STALE`), und bisherige
  Genehmigungen verfallen.

**Verlängern:** Ein laufender Grant wird durch einen neuen Antrag verlängert, der ihn nennt und dieselben Genehmigungen
verlangt. Es entsteht ein neuer Grant; ohne Unterbrechung bleibt der Zugang nur, wenn sich die Fenster überschneiden
(LH-FA-04.a, „Verlängerung“). Ein beendeter lebt nie wieder auf. Der neue hat denselben Empfänger und keinen größeren
Umfang.

**Gemeinsame Höchstdauer:** Zu einer Kette gehören alle Grants desselben Empfängers für mindestens eine gleiche
Ressource und Operation, zwischen denen weniger als `cooldown` der Vorgabe liegt, frühere wie spätere, auch noch nicht
begonnene und auch ohne `extends`. Es genügt, wenn Abstand und gemeinsame Ressource mittelbar über einen anderen Grant
der Kette bestehen. Treffen mehrere Vorgaben zu, gilt die längste Pause.

- Gezählt wird die Zeit, in der mindestens ein Grant der Kette gilt oder genehmigt ist; Lücken zählen nicht. Ein
  vorzeitig beendeter zählt bis zu seinem Ende, ein nie begonnener und beendeter gar nicht.
- Ein Grant entsteht nur, wenn die ganze Kette mit ihm `maxTotalDuration` einhält, sonst weist PAM ihn ab
  (`ACCESS_REQUEST_DENIED`). PAM prüft das in derselben unteilbaren Einheit, in der er entsteht; von zwei gleichzeitigen
  Anträgen sieht der zweite den ersten.
- Ist die Höchstdauer erreicht, entsteht erst nach der Pause wieder ein Grant.
- Hält eine Kette nach einer geänderten Vorgabe die Höchstdauer nicht mehr ein, enden bei der Neubewertung die Grants
  mit dem spätesten Beginn zuerst, bis sie sie einhält.

**Zurückziehen und Widerrufen:** Einen offenen Antrag zieht die beantragende Person oder der Empfänger zurück. Für einen
Workload handelt dabei und beim Widerruf jede ihm zugeordnete Person allein (`SPEC-063`). Einen Grant beendet eine
Person allein: sein Empfänger, wer ihn genehmigt hat oder wer die Berechtigung zum Widerrufen hat, auch begünstigt. Der
Widerruf wirkt sofort und wird nicht zurückgenommen. Endet ein Grant aus einem anderen Grund als `EXPIRED` oder
`SUPERSEDED`, endet auch jede noch nicht begonnene Verlängerung, und ein offener Antrag darauf wird `STALE`. Ein
Widerruf (`REVOKED`) beendet auch eine begonnene Verlängerung. Weitere Grants und Anträge des Empfängers an denselben
Ressourcen zeigt PAM der widerrufenden Person. Den Zugang entzieht PAM nach LH-FA-10; bis das bestätigt ist, bleibt er
verbleibende Exposition.

**Ausfall und Neustart:** Jeder Prozess der Installation führt Fristen, Beginn und Ende nach dem festgehaltenen Stand
weiter. Zwei gleichzeitige Entscheidungen zählen beide nur, wenn der Antrag bei der zweiten noch offen ist.

**Restore:** Jeder in der Sicherung offene Antrag ist `STALE`. Eine Genehmigung aus der Sicherung lässt nie einen neuen
Grant entstehen. **Grenze:** Grants, die nach der Sicherung entstanden und schon beendet sind, zählen in einer Kette
nur, soweit äußere Nachweise sie belegen (LH-FA-17). PAM zeigt den Genehmigenden, dass die Kette länger sein kann.

**Personen:** Jede Handlung verlangt eine eigene Berechtigung. Für nicht lesbare Zuordnungen gilt „Zuordnung nicht
lesbar“ (LH-FA-18.a). Beim Genehmigen zählt dabei nur die Zuordnung des Empfängers, die anderer Workloads nur mit
`excludeHolders`.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Zugriffsvorgabe oder Abbildung freigeben | zwei verschiedene | dürfen vorlegen, nicht freigeben |
| Abbildung zurückziehen | eine | zulässig |
| Zugriffsvorgabe zurückziehen | eine; zwei verschiedene, wenn danach eine andere Vorgabe dieselbe Ressource und Operation trifft | bei einer zulässig; bei zweien wie beim Freigeben |
| Antrag stellen | eine, auch für andere | zulässig |
| Erneutem Antrag einer anderen Person zustimmen | der Empfänger selbst | zulässig |
| Antrag genehmigen | so viele, wie die Vorgaben verlangen | ausgeschlossen, wer durch diesen Antrag begünstigt ist oder ihn gestellt hat |
| Antrag ablehnen | eine, die genehmigen dürfte | wie beim Genehmigen |
| Antrag zurückziehen | die beantragende Person oder der Empfänger, für einen Workload eine ihm zugeordnete Person | zulässig |
| Grant widerrufen | eine, auch der Empfänger, für einen Workload eine ihm zugeordnete Person | zulässig |

**Audit:** PAM hält jede Fassung von Vorgabe und Abbildung, jeden Antrag, jede Entscheidung mit Person, vertretener
Person, Begründung und Digest, jede Neubewertung mit Ergebnis und jede Abweisung fest.

### LH-FA-04.a — Bereitstellung im Zeitfenster

Wie PAM aus einem Grant einen nutzbaren Zugang macht und wann er bereit ist. Maßgeblich ist `parts` des Grants
(`SPEC-090`); den Stand führt PAM in `SPEC-101`.

**Grundsätze:**

- **Nichts vor dem Beginn.** PAM stellt kein Recht bereit und lässt nichts zu, bevor `notBefore` sicher erreicht ist,
  also um `maxClockSkew` (`SPEC-018`) später nach der eigenen Uhr.
- **Alles oder nicht bereit.** Bereit ist ein Grant erst, wenn jeder Teil im Ziel bestätigt ist und jede Voraussetzung
  außerhalb von PAM, auf die er wartet (LH-FA-19.a). Vorher gibt PAM kein Credential heraus und lässt keine Sitzung zu
  (`GRANT_NOT_READY`).
- **Der Zugang entsteht zuletzt.** Was eine Bedingung durchsetzt oder begrenzt, ist bestätigt, bevor PAM einen Teil
  bereitstellt, der allein schon Zugang gibt.
- **Verspätung verlängert nichts.** Das Ende bleibt, gleich wann der Zugang wirkt.

**Schritte:**

1. **Prüfen** nach LH-FA-18.a, Schritt 7, für jede Bindung des Grants. Scheitert eine Prüfung vorübergehend, wartet der
   Grant (LH-FA-02.a, „Beginn“).
2. **Aufzeichnen.** PAM leitet den Sollzustand ab (LH-FA-11.a) und zeichnet ihn in derselben Transaktion auf wie den
   Wechsel zu `ACTIVE`.
3. **Bereitstellen** in der Reihenfolge, die sich aus den Grundsätzen ergibt. Teile, die nicht voneinander abhängen,
   laufen nebeneinander.
4. **Bestätigen.** Jeder Teil `PROVISIONED` ist im Ziel nachgelesen; für `RELEASE` und `SESSION` sind die
   Voraussetzungen nach LH-FA-06.a oder LH-FA-08.a erfüllt, die PAM ohne eine Anforderung prüfen kann: Regel, Bindung,
   Nachweise, Bedingungen und bei einem verwalteten Credential dessen Stand (LH-FA-07.a, „Bezug zu Grants“). Eine
   Ausgabe löst das nicht aus, und eine Belegung durch andere hindert nur die einzelne Nutzung. Erst dann meldet PAM den
   Grant als bereit. Bei jeder Anforderung prüft es alles.

**Unvollständig:** Ist der Grant `provisionWithin` nach Beginn eines Versuchs nicht bereit oder scheitert ein Teil
endgültig, nimmt PAM die schon bereitgestellten Teile zurück, die Zugang geben, und eskaliert. Mit der Abbildung haben
zwei Personen das freigegeben.

- Für die Rücknahme gelten Belege, `maxRevocationTime` und Eskalation wie für einen Entzug (LH-FA-10.a); bis zum Beleg
  ist sie verbleibende Exposition. Teile, die nur begrenzen, bleiben. Überlebendes hält einen neuen Versuch nicht auf;
  es bleibt Exposition und geht in den späteren Entzug des Grants ein.
- Der Grant bleibt gültig. Ist das Fehlen der zurückgenommenen Rechte belegt, beginnt PAM von selbst neu, sobald das
  Hindernis behoben ist, höchstens bis zum Ende des Grants. Ist keines bekannt, versucht es das höchstens einmal je
  `maxEnvironmentAge` (`SPEC-018`), oder eine berechtigte Person stößt es an. Nach einem Mehr an effektiven Rechten
  beginnt es nicht von selbst (LH-FA-05.a).
- `provisionWithin` gilt nur bis zur Bereitschaft. Fällt ein bestätigter Teil später aus, ist der Grant nicht mehr
  bereit (`IN_PROGRESS`), aber PAM nimmt nichts zurück; über einen fehlenden Zugang entscheidet eine Person (LH-FA-18.a,
  „Abweichungen“).

**Ablauf:** Zwei Arten sind zu unterscheiden, und wer genehmigt, sieht, welche gilt:

- **Hart:** Verlangt der Grant `ABSOLUTE_EXPIRY`, beendet das Ziel oder der Vermittler jeden Teil selbst, auch wenn PAM
  ausfällt. PAM setzt das Ende dort um `maxClockSkew` früher als `notAfter`. Eine relative Laufzeit genügt nur, wenn sie
  bei jeder Ausstellung auf die verbleibende Zeit begrenzt ist. Ist die Durchsetzung für einen Teil nicht nachgewiesen,
  entsteht der Grant nicht (`GRANT_CONDITION_NOT_ENFORCED`).
- **Durch PAM:** Sonst entzieht PAM mit dem Ende (LH-FA-10.a). Fällt PAM aus, kann der Zugang bis zur Wiederkehr
  bestehen; danach entzieht es ihn vor jeder erweiternden Arbeit.

**Verspätete Wirkung:** Wird eine Bereitstellung erst nach dem Ende wirksam, auch durch einen Aufruf mit ungeklärtem
Ausgang, ist das verbleibende Exposition. PAM gibt nichts darauf frei und entzieht sie.

**Verlängerung:** Der alte Grant bleibt bis zu seinem eigenen Ende `ACTIVE`, auch wenn die Verlängerung schon begonnen
hat; ihr Beginn bricht keine Sitzung und keine Lease ab. Ist sie bereit, beginnen neue Sitzungen und Herausgaben unter
ihr. An seinem Ende ist der alte `ENDED`, mit `SUPERSEDED`, wenn die Verlängerung bereit ist, sonst mit `EXPIRED`; seine
Sitzungen und Leases enden mit ihm, gemeinsame Rechte bleiben (LH-FA-11.a). Wo nur eine Lease oder Sitzung zugleich
zulässig ist (LH-FA-06.a, „Erneute Herausgabe“; `maxParallel`), beginnt die neue erst nach dem Ende der alten. Ein
gemeinsamer Teil bleibt bestehen; PAM setzt sein Ende im Ziel erst neu, wenn der neue Grant `ACTIVE` ist. Bis dahin gilt
das alte. Ohne Unterbrechung bleibt der Zugang deshalb nur, wenn sich beide Fenster überschneiden, bei hartem Ende um
mindestens die doppelte `maxClockSkew`. PAM zeigt beim Antrag, ob das der Fall ist; in der Kette zählt die
Überschneidung einmal (LH-FA-03.a).

**Zu kurzes Fenster:** Ist ein Fenster mit hartem Ende nicht länger als die doppelte `maxClockSkew`, wäre es nie
nutzbar; PAM weist den Antrag ab (`ACCESS_REQUEST_DENIED`). Sonst zeigt es die nutzbare Zeit.

**Zeit, Neustart, Restore:** Ist die Zeit unklar, stellt PAM nichts bereit (`CLOCK_SKEW_EXCEEDED`) und entzieht weiter
nach der eigenen Uhr. Nach einem Neustart setzt es jeden Vorgang nach dem festgehaltenen Stand fort, zuerst Entzüge.
Nach einem Restore gilt LH-FA-18.a, „Restore“.

### LH-FA-05.a — Prüfung der effektiven Rechte

Wie PAM feststellt, was ein Empfänger im Ziel tatsächlich darf, und was gilt, wenn das mehr ist als genehmigt.
**Effektiv** ist jedes Recht, das ein Konto im Ziel nutzen kann, gleich auf welchem Weg: direkt, über Gruppen, durch
Übernahme einer Rolle, durch Delegation oder weil es sich das Recht selbst geben kann.

**Grundsätze:**

- **Die Abbildung begrenzt, das Ziel entscheidet.** Eine zu weite Rolle weist PAM schon bei der Abbildung ab
  (LH-FA-02.a). Ob der Empfänger zusammen mit dem, was er schon hat, mehr darf, zeigt erst das Lesen.
- **Nicht nachgewiesen heißt nicht zugesagt.** Was PAM nicht lesen kann, gilt nie als Beleg, dass nichts da ist.
- **PAM verkleinert keine Zusage.** Es erteilt keinen engeren oder breiteren Grant als den beantragten, sondern lehnt
  ab.
- **Was zählt:** allein ein Recht, das der Adapter als privilegiert nennt (`privileged`, `SPEC-123`). Übliche
  Grundrechte sind kein Mehr. Wer die Bindung freigibt, sieht `privileged`; wer eine Abbildung oder Notfallregel
  freigibt, sieht, welche ihrer Rechte nicht dazu gehören und deshalb an anderer Stelle nicht auffallen.
- **Selbst geben zählt als haben.** Kann ein Konto sich ein Recht verschaffen, hat es dieses Recht.

**Zusage der Begrenzung:** Eine Vorgabe, ein Antrag oder eine Notfallregel kann verlangen, dass der Empfänger im Bereich
der beteiligten Bindungen nicht mehr darf als genehmigt (`RIGHTS_BOUNDED`, `SPEC-087`). Ohne diese Bedingung prüft PAM
dasselbe, soweit der Adapter es kann, lehnt wegen eines Mehrs aber nicht ab: Es zeigt es an und meldet es.

**Konten des Empfängers:** Welches Konto im Ziel zu einer Person oder einem Workload gehört, sagt allein die Anwendung
(`SPEC-122`). PAM leitet es nie aus einem Namen ab.

- Ein Teil `PROVISIONED`, der einem Konto des Empfängers ein Recht gibt, verlangt genau ein zugeordnetes Konto, das
  allein ihm gehört. PAM fragt dafür beide Richtungen ab. Bei keinem oder mehreren Konten oder einem Konto, das nicht
  allein ihm zugeordnet ist, entsteht kein Grant (`TARGET_ACCOUNT_AMBIGUOUS`), ebenso, wenn die Zuordnung nicht lesbar
  ist (`TARGET_ACCOUNT_UNREADABLE`).
- Der Grant hält die stabile Kennung des Kontos fest (`accounts`, `SPEC-090`). PAM liest die Zuordnung beim Entstehen,
  beim Beginn und danach mindestens einmal je `maxEnvironmentAge`. Gehört das festgehaltene Konto nicht mehr allein dem
  Empfänger, endet der Grant (`REASSESSED`); der Entzug läuft gegen dieses Konto. Ist die Zuordnung nicht lesbar, läuft
  ein begonnener Grant weiter, und PAM eskaliert, wie bei Gruppen (LH-FA-02.a).
- Geprüft wird jedes Konto, das der Empfänger an den beteiligten Bindungen hat, und bei `RELEASE` und `SESSION` das
  Konto oder die Rolle, die er nutzt. Begrenzt der Vermittler eine Sitzung nachweislich (`OPERATION_RESTRICTION`), zählt
  statt der Rechte des Kontos, was er zulässt.

**Schritte:**

1. **Lesen** der effektiven Rechte dieser Konten über den Adapter (`SPEC-123`), beim Antrag zur Anzeige, unmittelbar vor
   der Bereitstellung und vor der Meldung als bereit (LH-FA-04.a).
2. **Abziehen,** was andere gültige Grants desselben Empfängers erlauben. Ein Recht, das erst aus mehreren Grants
   zusammen entsteht, zieht PAM nur ab, wenn ihre Abbildungen es nennen (`combined`, `SPEC-088`).
3. **Vergleichen** mit dem, was die Teile des Grants verschaffen (`conveys`, bei einem Notfall ohne Abbildung
   `SPEC-077`). Verglichen und abgezogen wird immer das Recht zusammen mit der Stelle, an der es gilt: Eines an `SCOPE`
   deckt dasselbe Recht an jeder Stelle des Bereichs der Bindung, eines an einer Ressource nur das an ihr. Ein gelesenes
   Recht ohne Ressource gilt im ganzen Bereich. Der Rest ist ein **Mehr**.
4. **Entscheiden:**

| Ergebnis | Mit `RIGHTS_BOUNDED` | Ohne |
|---|---|---|
| vollständig gelesen, kein Mehr | zulässig | zulässig |
| Mehr gefunden | abgelehnt (`EFFECTIVE_RIGHTS_EXCESSIVE`) | zulässig; wer genehmigt, sieht es, und es ist ein Befund (LH-FA-14.a) |
| unvollständig, nicht lesbar oder ein Weg nicht abgedeckt | abgelehnt (`EFFECTIVE_RIGHTS_UNPROVEN`) | zulässig; wer genehmigt, sieht „nicht nachgewiesen“ und warum |

**Erweiterte Rolle:** Verschafft die technische Rolle oder Mitgliedschaft eines Teils `PROVISIONED` im Ziel mehr, als
seine Abbildung in `conveys` nennt, ohne dass die Begrenzung nachgewiesen ist (`OPERATION_RESTRICTION`), vergibt PAM sie
nicht, auch ohne `RIGHTS_BOUNDED` (`GRANT_MAPPING_TOO_BROAD`), und eskaliert.

- **Lesen:** PAM liest dafür die Rechte der Rolle oder Gruppe selbst (`EFFECTIVE` mit `roles`, `SPEC-123`), beim Antrag,
  beim Entstehen des Grants und unmittelbar vor jeder Bereitstellung, auch einer erneuten. Hat PAM die Erweiterung schon
  gelesen, gilt sie weiter, bis eine vollständige Lesung sie nicht mehr zeigt. Sonst gilt, wenn die Rechte nicht lesbar
  sind, die letzte Zeile der Tabelle.
- **Folge:** Anträge lehnt PAM ab. Ein Grant ohne `RIGHTS_BOUNDED`, der die Rolle noch nicht oder nach einer Rücknahme
  nicht mehr hat, wartet damit; ein Notfallweg über sie ist nicht bereit (`EMERGENCY_PATH_NOT_READY`), und ein schon
  ausgelöster wartet ebenso.
- **Laufend:** Wer die Rolle durch einen laufenden Grant schon hat, behält sie ohne die Bedingung bis zu dessen Ende;
  das Mehr ist ein Befund.
- **Berichtigen:** Gemessen wird jeder Grant und jede Notfallregel an der Fassung der Abbildung, die sie nennen. Eine
  berichtigte Abbildung gilt nur für neue Anträge und eine neue Fassung der Notfallregel. Ein wartender Grant beginnt
  erst, wenn die Rolle selbst berichtigt ist, sonst endet er mit seinem Fenster; wer die neue Fassung freigibt, sieht
  das.
- **Nicht erfasst:** Rechte eines Kontos, die nicht aus dieser Rolle stammen, und Konten und Rollen in Teilen `RELEASE`
  und `SESSION` folgen allein der Tabelle.

Besteht der Grant schon, gilt mit der Bedingung:

- **Vor der Bereitstellung** beendet ein Mehr den Grant; ein nicht nachgewiesenes Ergebnis lässt ihn warten (LH-FA-02.a,
  „Beginn“).
- **Vor der Meldung als bereit** nimmt PAM, außer bei einem laufenden Entzug, bei beidem das Bereitgestellte zurück
  („Unvollständig“, LH-FA-04.a). Von selbst beginnt es nach einem Mehr nicht neu, weil es erst durch das Bereitstellen
  entstanden sein kann. Eine berechtigte Person stößt einen neuen Versuch an, wenn die Ursache im Ziel beseitigt ist.
- **Laufender Entzug:** Beruht ein Mehr allein auf einem Recht, das PAM gerade entzieht, entsteht ein neuer Grant
  trotzdem und wartet beim Beginn, bis der Entzug belegt ist. Vor der Meldung als bereit wartet PAM ebenso, ohne
  zurückzunehmen, höchstens bis `provisionWithin`; danach gilt „Unvollständig“, und PAM beginnt mit dem Beleg von selbst
  neu. Bei einem laufenden Grant gilt die Bedingung erst als weggefallen, wenn dieser Entzug überfällig ist
  (`REVOCATION_INCOMPLETE`).

**Während des Grants** liest PAM mindestens einmal je `maxInventoryAge` (`SPEC-018`) erneut. Zeigt sich mit der
Bedingung ein Mehr oder ist der Nachweis nicht mehr zu führen, ist die Bedingung weggefallen, und es gilt die
Entzugsvorgabe (`onConditionLost`, LH-FA-10.a). Eine einzelne gescheiterte Lesung wiederholt PAM bis zum Ablauf von
`maxInventoryAge`. Das Mehr selbst entfernt PAM nicht; es ist ein Befund.

**Nachweis:** Der Adapter erklärt je Klasse, welche Wege zu einem Recht er liest und welche das Produkt sonst kennt
(`RightsDecl`, `SPEC-123`). `RIGHTS_BOUNDED` ist nur zulässig, wenn ein zählender Nachweis belegt, dass er jeden Weg
liest, den Produktversion und Konfiguration kennen. Sonst ist es schon beim Freigeben der Abbildung oder der
Notfallregel `GRANT_CONDITION_NOT_ENFORCED`. Dasselbe gilt, wenn `conveys` ein Recht nennt, das der Adapter nicht kennt
(`known`); ohne die Bedingung zeigt PAM es der freigebenden Person. Wer eine Notfallregel mit dieser Bedingung freigibt,
sieht, dass sie nicht nutzbar ist, solange die Rechte nicht lesbar sind oder der Bestand zu alt ist.

**Nachfolge einer Bindung:** Ein neuer Adapter kann Konten und Rechte anders nennen. PAM fragt deshalb vor der Freigabe
für den Empfänger jedes nicht beendeten Grants unmittelbar nacheinander an beiden Bindungen und zeigt beide Kennungen.
Übersetzt wird nur, wenn das festgehaltene Konto an der alten noch allein dem Empfänger gehört und er an der neuen genau
eines hat, das allein ihm gehört. Sonst, auch wenn eine Zuordnung nicht lesbar ist, endet der Grant mit dem Übergang,
und die freigebende Person sieht das vorher; sein Entzug läuft gegen das alte Konto. Für die Namen der Rechte gilt
`SPEC-034`.

**Audit:** PAM hält je Prüfung Grant, Konten, Zeitpunkt, Ergebnis, Vollständigkeit und Zahl der Rechte im Mehr fest,
ihre Namen nur im Befund.

**Grenzen:** Die Zusage gilt für den Bereich der beteiligten Bindungen, nicht für andere Ziele, unbekannte Konten oder
Wege außerhalb des Produkts. Zwischen zwei Lesungen kann im Ziel ein Mehr entstehen, das PAM erst danach bemerkt. Ob die
Anwendung alle Konten nennt, kann PAM nicht prüfen.

### LH-FA-06.a — Herausgabe eines Credentials

Das Verfahren, mit dem ein berechtigter Empfänger den Wert eines Credentials erhält. Es kennt zwei Wege: Ein
**verwaltetes Credential** (`SPEC-051`) liegt im Credential-Speicher und wird herausgegeben (`CREDENTIAL_RELEASE`). Ein
**dynamisches Credential** erzeugt der Adapter für genau eine Herausgabe (`DYNAMIC_CREDENTIAL`); es hat eine **Lease**,
also eine Kennung mit Ende. Den Zugang ohne Offenlegung regelt LH-FA-08.a.

**Begriffe:** Eine **Übergabe** ist ein einzelner Vorgang für einen Empfänger, einen Grant und ein Konto oder eine Lease
(`SPEC-054`). Sie ist **verbraucht**, sobald PAM den Wert übergeben kann, nicht erst, wenn der Empfänger ihn hat.
**Empfänger** ist das Subjekt des Grants: eine Person oder ein technischer Dienst (**Workload**), etwa für Deployments.

**Grundsätze:**

- **Höchstens einmal.** Eine Übergabe gibt höchstens einmal einen Wert aus. PAM hält den Verbrauch dauerhaft fest, bevor
  es den Wert übergibt. Wie oft der Empfänger den Wert danach nutzt, begrenzt das nicht.
- **Verbraucht heißt bekannt.** Ab dem Verbrauch gilt der Wert als dem Empfänger bekannt, auch bei unbekanntem Ausgang.
- **Kein Zwischenlager.** PAM hält den Wert nur im laufenden Aufruf und reicht ihn an den Empfangsvertrag der Anwendung
  durch (`SPEC-055`). Dieser Weg ist der autorisierte Übergabepfad der Herausgabe (LH-QA-03): PAM speichert, verwendet
  und protokolliert den Wert nicht und gibt keinen Abholschein aus, mit dem ihn jemand später holen könnte.
- **Kein Sollzustand.** Weder ein Abgleich noch eine fehlende Lease noch ein Neustart löst eine Herausgabe aus. Jede
  beginnt mit einer Anforderung des Empfängers.
- **Rückgabe entwertet nicht.** Der Zugang endet erst mit belegtem Wechsel oder belegtem Ende der Lease.

**Grenze:** Ob der Empfänger den Wert kopiert oder weitergibt, kann PAM nicht verhindern. Nach dem Empfangsvertrag
schützt die Anwendung den Weg bis zum Empfänger; PAM kann das nicht prüfen. Eine Lease wird nicht verlängert: Wer länger
Zugang braucht, fordert mit gültigem Grant eine neue an.

**Herausgaberegel:** Jede Herausgabe verlangt eine freigegebene Regel (`SPEC-053`), die das Konto oder die Rolle
erfasst. Freigeben verlangt zwei verschiedene Personen: Eine legt vor, eine andere gibt frei. Die freigebende ist an
keinem Konto und keiner Rolle der Regel begünstigt und von keiner Notfallregel dafür als auslösende Person genannt
(LH-FA-09.a, „Andere Regeln“); sonst ist das `FOUR_EYES_VIOLATION`. „Begünstigt“ gilt im ganzen Verfahren wie unter
„Fehlen im Ziel feststellen“ (LH-FA-18.a). Das schließt Personen ein, die einem Workload zugeordnet sind. Ist einem
Workload niemand zugeordnet, ist er unbekannt oder ist seine Zuordnung nicht lesbar (`SPEC-063`), gibt PAM ihm nichts
heraus (`CREDENTIAL_RELEASE_DENIED`). Beide sehen, wer den Wert zugleich kennen kann und wie lange ein bekannter Wert
nach dem Ende eines Grants gelten kann. Zurückziehen darf eine Person allein, auch eine begünstigte, denn es beendet nur
neue Herausgaben. Bis zum Verbrauchen muss die Fassung, unter der eine Übergabe begann, die geltende sein. Danach gelten
ihre Fristen für die Übergabe und ihre Lease weiter, auch für eine Lease ohne Verbrauch; ist die Fassung nicht bekannt,
tritt `maxEnvironmentAge` an die Stelle von `retryInterval`. Ruht eine Herausgaberegel nach einer Überprüfung, gilt
LH-FA-15.a, „Ruhen“.

**Schritte:**

1. **Anfordern.** Der Empfänger fordert über die Anwendung mit einer eigenen `requestId` an und nennt Grant, Konto oder
   Rolle und Zweck. Eine schon bekannte `requestId` liefert nur den Stand ihrer Übergabe, nie einen Wert
   (`CREDENTIAL_HANDOVER_CONSUMED`, wenn sie verbraucht ist). Weicht der Inhalt ab, weist PAM sie ab.
2. **Prüfen.** Schlägt eine Prüfung fehl, gibt PAM nichts heraus:
   - Wer anfordert, ist selbst der Empfänger, nicht eine Vertretung. Für einen Workload fordert keine Person an. Der
     Grant ist gültig und bereit und erfasst Konto oder Rolle und Zweck (`CREDENTIAL_RELEASE_DENIED`). Ist er gültig,
     aber nicht bereit, ist es `GRANT_NOT_READY`.
   - Die Anmeldung erfüllt die Stärke, die der Grant verlangt, und ist nicht älter, als Grant und Regel zulassen
     (`CREDENTIAL_RELEASE_DENIED`). Bei einem Workload tritt an ihre Stelle sein Nachweis aus dem vertrauenswürdigen
     Authentisierungskontext (LH-FA-01): Er ist geprüft, noch gültig und nicht älter als erlaubt. Eine selbst behauptete
     Identität genügt nicht. Verlangt der Grant etwas, das nur eine Person erfüllen kann, etwa MFA, gibt PAM einem
     Workload nichts heraus.
   - Jede Bedingung des Grants ist durchgesetzt. Verbietet er die Offenlegung, gibt PAM nichts heraus. Verlangt er ein
     hartes Ende, muss das Ziel den Zugang mit diesem Credential selbst beenden (`ABSOLUTE_EXPIRY`). Sonst ist es
     `GRANT_CONDITION_NOT_ENFORCED`.
   - Die Bindung ist in PAM und in der BLF `ACTIVE`, ohne Freigabesperre, der Adapter ist zugelassen, die Zielumgebung
     eben gelesen und die Fähigkeit für die Klasse nachgewiesen.
   - Für Empfänger und Konto oder Rolle ist keine andere Übergabe offen, und „Erneute Herausgabe“ lässt sie zu
     (`CREDENTIAL_RELEASE_DENIED`).
3. **Wert beschaffen.** Bei einem verwalteten Credential gilt „Verwaltetes Credential“, bei einem dynamischen
   „Dynamisches Credential“.
4. **Verbrauchen.** PAM wiederholt die Prüfungen aus Schritt 2 und 3 an seinen eigenen Daten und hält `DELIVERING`, die
   Kenntnis des Empfängers und das Audit-Ereignis fest. Beides ist eine unteilbare Einheit: Ändern sich zugleich Grant,
   Regel, Bindung, Stand des Credentials oder die Kenntnis eines anderen, scheitert sie. Dann verwirft PAM den Wert, und
   die Übergabe ist `FAILED`.
5. **Übergeben.** PAM ruft den Empfangsvertrag genau einmal auf. Bestätigt er bis `deadline`, ist die Übergabe
   `DELIVERED`. Bei Ausnahme, Zeitüberschreitung oder Absturz ist sie `UNCONFIRMED` (`CREDENTIAL_HANDOVER_UNCONFIRMED`).
   PAM wiederholt nie.

**Verwaltetes Credential:** PAM gibt nur heraus, was es auch wechseln kann; sonst ließe sich ein bekannter Wert nicht
beenden. Für das Konto gilt eine Wechselregel, die zu `mode` passt (`SPEC-044`), alle Operationen, die ein Wechsel beim
Beginn braucht, sind nachgewiesen, und kein schützender Anlass ist offen, dessen Versuch gescheitert ist. Sonst ist es
`CREDENTIAL_RELEASE_DENIED`. Ein `GRANT_END`, der nur wartet, hindert nicht. Ein Konto, das eine Sitzungsregel mit
`exclusivePath` erfasst, kann keine Herausgaberegel erfassen; das gilt auch, solange unter einer früheren Fassung noch
eine Sitzung oder Zulassung offen ist (LH-FA-08.a, „Alleiniger Weg“). PAM prüft das auch bei jeder Herausgabe. Was wer
freigibt, zu Zielkonten bestätigt, die keine Ressource von PAM sind, steht ebenfalls dort.

- PAM gibt nur die geltende Generation heraus und nur unter den Bedingungen in LH-FA-07.a, „Bezug zu Grants“. Der letzte
  `check` liegt höchstens `maxCheckAge` der Regel zurück; sonst prüft PAM vorher neu.
- PAM löst die Referenz vor dem Verbrauchen auf. Gelingt das nicht, ist die Übergabe `FAILED` und nichts bekannt
  geworden (`CREDENTIAL_STORE_UNAVAILABLE`). Ist beim Verbrauchen eine andere Generation die geltende, ist sie ebenfalls
  `FAILED`, und der Empfänger fordert neu an.
- **Alleinige Nutzung** (`EXCLUSIVE`): PAM gibt nichts heraus, solange ein anderer die geltende Generation kennen kann
  (`CREDENTIAL_IN_USE`), auch ein Unbekannter nach einem Restore (`unknownHolders`, `SPEC-051`). Der Weg wird frei, wenn
  dessen Grant endet und der Wechsel dazu abgeschlossen ist. Ein Verbraucher der Wechselregel zählt immer als anderer.
  PAM weist deshalb eine Regel mit `EXCLUSIVE` ab, die ein Konto mit Verbrauchern erfasst; kommt einer später hinzu,
  gilt `CREDENTIAL_IN_USE`.
- **Gemeinsame Nutzung** (`SHARED`): Mehrere Empfänger dürfen dieselbe Generation kennen. Das verlangt in der Regel eine
  Begründung, mit der beide Personen die Exposition ausdrücklich annehmen; hat das Konto Verbraucher, nennt sie diese.
  Im Ziel lässt sich dann nicht unterscheiden, wer gehandelt hat.
- Endet der Grant, entsteht der Anlass `GRANT_END` (LH-FA-07.a). Bis zum Abschluss des Wechsels bleibt die Kenntnis
  verbleibende Exposition.

**Dynamisches Credential:** Verlangt `DYNAMIC_CREDENTIAL` und `CREDENTIAL_REVOCATION`. Die **Rolle** ist die beim
Credential-Dienst eingerichtete Vorschrift, nach der er Konto und Rechte erzeugt. Ihre Rechte sind Teil der Zielumgebung
(`SPEC-002`); ändern sie sich, gilt `TARGET_ENVIRONMENT_CHANGED`.

- PAM hält `ISSUING` mit `deadline` und `notAfter` dauerhaft fest und ruft erst dann `issue` auf, höchstens einmal je
  Übergabe. Prüfung und Festhalten sind auch hier eine unteilbare Einheit, sodass aus gleichzeitigen Anforderungen nur
  eine Ausgabe entsteht. `notAfter` liegt weder nach dem Ende des Grants noch später als `maxLease` der Regel und
  berücksichtigt `maxClockSkew`.
- `ISSUED`: PAM hält die Lease beim Verbrauchen mit fest. Endet sie nach `notAfter` oder gelingt das Verbrauchen nicht,
  übergibt PAM den Wert nicht. Es hält die Lease an der Übergabe fest, diese ist `FAILED`, und PAM widerruft die Lease.
  Lässt sich auch das nicht festhalten, gilt „Unbekannte Ausgabe“.
- `NOT_SENT` und `REJECTED`: Es entstand nichts; die Übergabe ist `FAILED`.
- `UNKNOWN`, Ausnahme, Zeitüberschreitung oder Absturz vor dem Verbrauchen: Es gilt „Unbekannte Ausgabe“.
- Ist die Übergabe `UNCONFIRMED`, widerruft PAM die Lease sofort, außer bei einer nach einem Restore nachgebildeten mit
  belegtem Grant.

**Unbekannte Ausgabe:** Die Übergabe ist `UNRESOLVED` (`CREDENTIAL_ISSUE_UNRESOLVED`), und PAM ruft `issue` dafür nie
wieder auf. Es sucht mit `find` nach einer Lease mit dieser `operationId`, mindestens einmal je `retryInterval` der
Regel. Findet es eine, hält PAM sie an der Übergabe fest, diese ist `FAILED`, und PAM widerruft die Lease, denn ihr Wert
ist verloren oder in unbekannter Hand. Findet es keine, bleibt die Übergabe offen, bis kein Aufruf mehr wirken kann:
nach `deadline` zuzüglich der nachgewiesenen Frist `lateEffectBound` (`SPEC-056`), ohne sie erst nach `PROCESS_ENDED`
durch zwei nicht begünstigte Personen (`SPEC-039`). Zeigt dann ein neu begonnenes `find` mit `complete = true` keine
Lease, ist die Übergabe `FAILED`. PAM eskaliert spätestens nach `maxEscalationTime` (`SPEC-018`).

**Lease beenden:** PAM widerruft eine Lease, wenn ihr Grant endet, widerrufen oder eingeschränkt wird, der Empfänger sie
zurückgibt oder eine berechtigte Person es anordnet. Das läuft wie ein Entzug auch unter einer Freigabesperre.

- `revoke` schränkt nur ein und ist nachweislich wiederholbar. PAM wiederholt es mindestens einmal je `retryInterval`,
  bis `find` die Lease als `ENDED` zeigt. Die Antwort auf `revoke` genügt nicht.
- Bis dahin ist die Lease verbleibende Exposition. Ist sie nach `maxRevocationTime` nicht beendet, eskaliert PAM
  (`SPEC-018`).
- Läuft eine Lease von selbst ab, prüft PAM auch das mit `find`. Zeigt das Ziel sie nach ihrem Ende noch als `ACTIVE`,
  widerruft PAM sie und eskaliert.
- **Fehlende Lease:** Löscht der Credential-Dienst beendete Leases, prüft der Adapter das Ende im Ziel und meldet
  `ENDED` (`SPEC-056`). Zeigt ein vollständiges `find` sie gar nicht, ist das kein Beleg für ihr Ende. Sie ist
  `MISSING`; PAM meldet `CREDENTIAL_LEASE_MISSING`, stellt nichts neu aus und führt die Exposition weiter, bis `find`
  ihr Ende zeigt oder zwei nicht begünstigte Personen `EXPOSURE_END` feststellen (`SPEC-039`). Mit der zweiten
  Feststellung ist sie `ENDED`.
- Ordnet eine Person das Ende an, etwa bei Verdacht, zeigt PAM ihr, dass der Empfänger mit gültigem Grant eine neue
  Lease anfordern kann. Soll der Zugang enden, widerruft sie den Grant.
- Sitzungen und Token, die mit dem Credential entstanden sind, können sein Ende überleben. PAM führt sie getrennt als
  Exposition (LH-FA-10).

**Erneute Herausgabe:** Je Empfänger gibt PAM jede Generation eines verwalteten Credentials einmal heraus, auch wenn er
mehrere Grants für das Konto hat. Nach einem abgeschlossenen Wechsel darf er die neue anfordern. Eine Übergabe, die
`FAILED` ist, ohne verbraucht zu sein, zählt nicht. Eine dynamische Übergabe ist wieder möglich, sobald die vorige
beendet und keine Lease daraus mehr offen ist; ein Empfänger hat je Rolle einer Bindung höchstens eine offene Lease.

Für einen Workload heißt das: Startet er neu oder läuft er in mehreren Instanzen, erhält er denselben Wert nicht noch
einmal, sondern braucht einen Ersatz oder nach dem Ende der alten eine neue Lease. Ein dauerhaft laufender Dienst gehört
als Verbraucher in die Wechselregel (`SPEC-044`).

- **Ersatz:** Soll der Empfänger dieselbe Generation noch einmal erhalten, etwa nach `UNCONFIRMED` oder weil er den Wert
  verloren hat, genehmigt das vorher eine andere, nicht begünstigte Person (`ReplacementApproval`, `SPEC-054`). Sie
  sieht den Ausgang der vorigen Übergabe. Danach fordert der Empfänger mit neuer `requestId` an und nennt die
  Genehmigung. Sie gilt für eine verbrauchte Übergabe und bis zum Ende des Grants, zu dem sie erteilt ist; scheitert
  eine Übergabe, ohne verbraucht zu sein, bleibt sie nutzbar. Sie verfällt (`EXPIRED`) mit dem Ende des Grants, mit
  einem Verdacht und mit einem abgeschlossenen Wechsel. Die vorige Übergabe darf zu einem anderen Grant desselben
  Empfängers gehören.
- **Verdacht:** Kann ein anderer den Wert erhalten haben, ist das ein Verdacht (`COMPROMISE`, LH-FA-07.a), und einen
  Ersatz gibt es nicht. Bei einer Lease heißt das Widerruf. Wer genehmigt, bestätigt, dass kein solcher Verdacht
  besteht.

**Rückgabe:** Der Empfänger kann einen Grant vorzeitig zurückgeben. Damit endet der Grant; für den Wert gilt danach
dasselbe wie nach jedem anderen Ende.

**Ausfall und Neustart:** Maßgeblich ist `deadline`, nicht der Neustart. Ist sie ohne Ergebnis vergangen, setzt jeder
Prozess der Installation den Zustand: aus `DELIVERING` wird `UNCONFIRMED`, aus `ISSUING` `UNRESOLVED`, aus `CHECKING`
`FAILED`. Eine spätere Antwort ändert das nicht mehr; PAM verwirft ihren Wert, und eine Lease daraus beendet es nach
„Unbekannte Ausgabe“.

**Restore:** Für jeden wiederhergestellten Mandanten (LH-FA-18.a, „Restore“) gilt; bis es abgeschlossen ist, gibt PAM an
der betroffenen Bindung nichts heraus:

1. **Verwaltete Credentials.** Eine Übergabe ohne äußeren Nachweis gilt als verbraucht. PAM bildet sie je Empfänger mit
   belegtem gültigem Grant und geltender Generation als `UNCONFIRMED` nach. Er erhält dieselbe Generation nur als
   Ersatz, eine neue nach einem abgeschlossenen Wechsel. Jede Genehmigung eines Ersatzes in `OPEN` ist danach `EXPIRED`,
   denn sie kann schon verbraucht sein.
2. **Kenntnis Unbekannter.** Ist nicht belegt, wer eine Generation in der verlorenen Zeit erhalten hat, setzt PAM
   `unknownHolders` am Credential, führt das als verbleibende Exposition und öffnet den Anlass `GRANT_END`. Beides endet
   erst mit einem abgeschlossenen Wechsel, dessen Wert nach dem Restore erzeugt wurde.
3. **Leases sofort lesen.** Nr. 3 und 4 gelten je Klasse mit `issues` im Profil (`SPEC-001`). PAM liest mit `find` alle
   Leases der Adapterinstanz und vergleicht sie mit den Übergaben aller ihrer Bindungen. Kennt PAM die Übergabe, bleibt
   die Lease an ihr; ist sie `UNRESOLVED`, gilt „Unbekannte Ausgabe“. Kennt PAM sie nicht, bildet es sie nur nach, wenn
   äußere Nachweise die Übergabe und den gültigen Grant belegen; sie ist dann `UNCONFIRMED`. Jede andere Lease widerruft
   es.
4. **Späte Ausgaben abwarten.** Ein `issue` aus der verlorenen Zeit kann noch wirken. PAM wartet `lateEffectBound` nach
   dem Restore, ohne diese Frist bis `PROCESS_ENDED` für Bindung und Klasse. Erst ein danach begonnenes `find` mit
   `complete = true` schließt den Abgleich ab. Bleibt es unvollständig, ist das unbekannte Exposition, und PAM eskaliert
   sie. Dann schließen auch zwei nicht begünstigte Personen den Abgleich ab, mit `EXPOSURE_END` für Bindung und Klasse,
   sobald kein Aufruf mehr wirken kann.

**Stilllegung und Nachfolge:** Offen ist eine Übergabe, bis sie `DELIVERED`, `UNCONFIRMED` oder `FAILED` ist, und eine
Lease, bis ihr Ende belegt ist. Für beide gelten die Regeln der LH-FA-18.b zu Vorgängen des Wegs `PAM`. Mit
`BINDING_RETIRING` gibt PAM an der Bindung nichts mehr heraus. Vor einer Nachfolge ordnet danach eine berechtigte Person
das Ende aller ihrer Leases an; PAM zeigt ihr vorher die betroffenen Empfänger. `FIND` und `REVOKE` laufen nach einer
Aktualisierung des Adapters auch mit den jetzt freigegebenen Nachweisen (`SPEC-006`).

**Personen:** Jede Handlung verlangt eine eigene Berechtigung.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Herausgaberegel freigeben | zwei verschiedene | dürfen vorlegen, nicht freigeben; ebenso auslösende Personen einer Notfallregel dafür |
| Herausgaberegel zurückziehen | eine | zulässig |
| Credential anfordern | der Empfänger selbst, Person oder Workload | – |
| Ersatz genehmigen, auch für einen Workload | eine, nicht der Empfänger | ausgeschlossen |
| Lease vorzeitig beenden, auch alle vor einer Nachfolge oder Aktualisierung | eine | zulässig |
| `PROCESS_ENDED` oder `EXPOSURE_END` feststellen | zwei verschiedene | ausgeschlossen |

**Audit:** PAM hält Empfänger, Grant, Zweck, Konto oder Rolle, Generation oder Lease-Kennung, Ausgang und jede Abweisung
fest, nie einen Wert und nie eine `SecretRef`. Lässt sich das Ereignis nicht dauerhaft sichern, gibt PAM nichts heraus
(LH-FA-16). In einem Notfall genügt der Ersatznachweis (LH-FA-09.a).

### LH-FA-07.a — Wechsel eines Credentials

Das Verfahren, mit dem PAM das Passwort oder den Schlüssel eines verwalteten Kontos wechselt. Es nutzt den Weg `PAM`
(`SPEC-003`) und verlangt die Fähigkeit `CREDENTIAL_ROTATION`. Herausgabe, Widerruf einzelner Leases und Sitzungen
regelt es nicht.

**Begriffe:** Ein **Credential** gehört zu genau einem Konto einer Bindung; PAM führt seinen Stand in `SPEC-051`. Jeder
Wechsel erzeugt eine neue **Generation**; ihre Nummer steigt. Der **Credential-Speicher** ist der externe
Credential-Dienst des Betreibers (`SPEC-042`). Ein **Verbraucher** ist ein System, das sich mit dem Credential anmeldet,
etwa ein Dienst.

**Grundsätze:**

- **PAM hält keinen Klartext.** Der Speicher erzeugt den neuen Wert und bewahrt ihn auf. PAM führt nur Referenz,
  Generation und Zustand. Unmittelbar vor dem Aufruf löst PAM die Referenz für den Adapter auf und reicht den Wert nur
  an diesen Aufruf durch (`SPEC-043`). Dieser Weg ist der autorisierte Übergabepfad des Wechsels (LH-QA-03): PAM
  speichert, verwendet und protokolliert den Wert nicht, und der Adapter behält ihn nicht.
- **Erst sichern, dann setzen.** Der neue Wert liegt im Speicher, bevor der Adapter ihn im Ziel setzt.
- **Nichts Geltendes vernichten.** PAM lässt eine Generation erst vernichten, wenn feststeht, dass sie im Ziel nicht
  gilt und kein Aufruf sie noch setzen kann. Bleibt das unklar, bleibt der Wert im Speicher.
- **Ein Vorgang je Credential.** Zwei Wechsel desselben Credentials laufen nie zugleich.
- **Kein Weg zurück.** PAM setzt nie eine frühere Generation wieder ein, auch nicht nach einem Fehler oder Restore.
- **Erfolg nur durch Beobachtung.** Die Antwort auf einen Schreibaufruf genügt nicht. Maßgeblich ist, was das Ziel
  danach annimmt.

**Grenze:** Hält ein Ziel mehrere Werte nebeneinander (`PARALLEL`) und kann nicht zeigen, ob weitere gelten, lässt sich
das Ende unbekannter Werte nie belegen; PAM weist die Freigabe einer Regel dafür ab (`CAPABILITY_NOT_EVIDENCED`,
`SPEC-044`). Ein Credential, das das Ziel selbst erzeugt, etwa manche API-Schlüssel, lässt sich nicht vorher sichern;
dafür gilt das Verfahren nicht. Den Zugang, mit dem der Adapter selbst arbeitet, wechselt PAM nie; ihn ordnet allein der
Betreiber zu (`SPEC-005`).

**Wechselregel:** Jeder Wechsel verlangt eine freigegebene Regel (`SPEC-044`), die das Konto erfasst. Sie legt vorab
Speicher, Alter, Verbraucher und Überlappung fest. Ohne sie wechselt PAM nicht; ein Anlass, der einen Zugang beenden
soll, ist dann verbleibende Exposition und wird eskaliert.

- **Freigeben** verlangt zwei verschiedene Personen: Eine legt vor, eine andere gibt frei. Die freigebende ist an keinem
  erfassten Konto begünstigt („Fehlen im Ziel feststellen“, LH-FA-18.a), keinem Verbraucher zugeordnet und von keiner
  Notfallregel dafür als auslösende Person genannt (LH-FA-09.a, „Andere Regeln“); sonst ist das `FOUR_EYES_VIOLATION`.
  Beide sehen, welche Verbraucher unterbrochen werden können und wie lange die alte Generation gelten darf.
- **Wer einem Verbraucher zugeordnet ist,** liest PAM beim Freigeben und Zurückziehen mit dessen `principal` über die
  Anwendung (`SPEC-063`). Ist die Zuordnung nicht lesbar, lehnt PAM beides ab (`WORKLOAD_ASSIGNMENT_UNREADABLE`). Ist
  der Verbraucher unbekannt, lehnt es nur das Freigeben ab (`WORKLOAD_UNKNOWN`).
- **Zurückziehen** verlangt ebenfalls zwei verschiedene Personen mit derselben Abgrenzung; auslösende Personen einer
  Notfallregel dafür dürfen es auch nicht vorlegen (LH-FA-09.a, „Andere Regeln“). Zwei sind nötig, denn danach wechselt
  PAM auch bei Verdacht nicht mehr. Beide sehen das, jeden offenen Anlass und wer den geltenden Wert kennen kann.
  Solange ein Vorgang offen ist, ist es unzulässig.

**Aufnahme eines Kontos:** PAM liest die stabile Kennung des Kontos über den Adapter (`identify`) und hält sie fest. Für
ein Konto mit BLF-Anteil geschieht das nach verifizierter Anlage oder abgeschlossener Übernahme. Ein vorhandenes Konto
an einer Bindung ohne BLF-Anteil nennt die Regel einzeln; PAM liest seine Kennung beim Vorlegen, hält sie an der
vorgelegten Fassung fest (`identities`), zeigt sie der freigebenden Person, liest sie unmittelbar vor der Freigabe
erneut und nimmt das Konto mit der Freigabe auf. Weicht sie ab, ist die Vorlage hinfällig. Ist die vorlegende Person
begünstigt, zeigt PAM ihr den Wert nicht. Weicht die Kennung später ab, schreibt der Adapter nicht
(`CREDENTIAL_IDENTITY_MISMATCH`). Sobald kein Vorgang offen ist, endet das alte Credential (`RETIRED`), und das Konto
wird nie von selbst neu aufgenommen: bei BLF-Anteil nach „Ersetzte Ressource“ (LH-FA-18.a), sonst mit einer neu
freigegebenen Fassung der Regel, die die neue Kennung zeigt.

**Anlässe:**

| Anlass | Auslöser | Beginn |
|---|---|---|
| `INITIAL` | Das Konto ist verifiziert angelegt und braucht ein nutzbares Credential | sofort, ohne Freigabesperre |
| `DUE` | Die Generation erreicht `maxAge` der Regel | wartet auf Grants, die den Wert verwenden, höchstens bis `latestAge`; ohne Freigabesperre |
| `GRANT_END` | Ein Grant endet oder PAM nimmt seinen Zugang nach `WITHDRAW` zurück (LH-FA-19.a), dessen Empfänger den Wert kennen kann | wartet auf andere gültige Grants, die den Wert verwenden oder deren Empfänger ihn kennen kann, außer auf solche, deren Zugang PAM selbst gerade zurücknimmt oder zurückgenommen hat (`WITHDRAWING`, `WITHDRAWN`, `SPEC-101`), höchstens `maxGrantWait`; nach einem Notfall sofort (LH-FA-09.a) |
| `TAKEOVER` | Ein vorhandenes Konto ist übernommen oder aufgenommen | sofort |
| `COMPROMISE` | Eine berechtigte Person meldet einen Verdacht, oder eine Zugangssperre entsteht (LH-FA-10.a) | sofort |
| `ORDERED` | Eine berechtigte Person ordnet nach einem gescheiterten oder aufgegebenen Vorgang oder bei unbekanntem Stand einen neuen an | sofort; ohne offenen schützenden Anlass nur ohne Freigabesperre |

`GRANT_END`, `TAKEOVER` und `COMPROMISE` sind **schützende** Anlässe: Sie laufen wie ein Entzug auch unter einer
Freigabesperre. Bis zum Abschluss führt PAM die Kenntnis des alten Werts als verbleibende Exposition und eskaliert sie,
auch während `GRANT_END` wartet. Einen Verdacht darf eine Person allein melden, auch eine begünstigte.

**Offene Anlässe** hält PAM mit Zeitpunkt am Credential, unabhängig vom Vorgang. Ein abgeschlossener Wechsel erfüllt
jeden, der bis dahin entstanden ist, mit zwei Ausnahmen: `COMPROMISE` nur, wenn der neue Wert nach der Meldung erzeugt
wurde, und `GRANT_END` nur, wenn der Empfänger den neuen Wert nicht erhalten hat oder allein durch einen anderen
gültigen Grant oder als Verbraucher der Regel. Ein `GRANT_END`, den ein Restore wegen Kenntnis Unbekannter geöffnet hat
(LH-FA-06.a), verlangt wie `COMPROMISE` einen danach erzeugten Wert. Sind nach einem Abschluss noch Anlässe offen,
beginnt PAM den nächsten Wechsel. Für jeden Anlass beginnt PAM höchstens einmal von selbst, damit sich dieselbe
Abweisung nicht endlos wiederholt; Ausnahmen nennen allein „Planmäßig deaktiviertes Konto“ und „Restore“. Scheitert der
Vorgang, mit dem es das tat, bleibt der Anlass offen, wird eskaliert, und eine berechtigte Person ordnet den nächsten an
oder meldet einen neuen Verdacht.

**Schritte:**

1. **Prüfen.** Vor dem Beginn und unmittelbar vor jedem schreibenden Aufruf prüft PAM:
   - Die Bindung ist in PAM und in der BLF `ACTIVE`, und der Adapter ist zugelassen (`SPEC-024`). Nennt die BLF den
     Grund `RESTORE`, läuft nur ein Vorgang mit schützendem Anlass.
   - Die Zielumgebung ist eben gelesen, und die Operation ist für die Klasse nachgewiesen („Nachweise eines begonnenen
     Vorgangs“). Beim Beginn sind es alle, die der Wechsel braucht: `IDENTIFY`, `CHANGE` und `CHECK`, bei `PARALLEL`
     auch `INVALIDATE`.
   - Führt die BLF das Konto, ist es dort verifiziert, und weder eine Übernahme noch ein Auftrag, der es anlegt oder
     löscht, noch `identityChanged` noch `identityUnproven` steht dagegen.
   - Eine Freigabesperre hält ohne schützenden Anlass allein `change` an. `check`, `promote` und `invalidate` laufen
     weiter, weil sie nichts erweitern.
2. **Vorgang anlegen.** In einer Transaktion sperrt PAM das Credential und legt den Vorgang mit neuer Generation und der
   geltenden Fassung der Regel an (`SPEC-045`). Ist schon einer offen oder kann ein früherer Aufruf noch wirken,
   entsteht kein zweiter.
3. **Neuen Wert sichern.** PAM ruft `prepare` am Speicher auf. Der Aufruf ändert das Ziel nicht und liefert für
   denselben Vorgang immer dieselbe Generation; ist der Speicher nicht erreichbar, wiederholt PAM ihn. Weist der
   Speicher ihn ab, etwa wegen eines unbekannten Profils, ist der Vorgang `FAILED` (beides
   `CREDENTIAL_STORE_UNAVAILABLE`).
4. **Im Ziel setzen.** PAM hält `CHANGING` mit `deadline` dauerhaft fest und ruft erst dann `change` auf. Der Adapter
   prüft vorher die Kennung des Kontos und schreibt höchstens einmal.
   - `APPLIED`: weiter mit Schritt 5.
   - `NOT_SENT`: Es ging nichts an das Ziel. Ist vorher kein Aufruf des Vorgangs gesendet, steht er wieder in `READY`,
     und PAM darf nach erneuter Prüfung aufrufen, höchstens einmal je `retryInterval` der Regel. Sonst bleibt er
     `UNRESOLVED`, und ein weiterer Versuch braucht wieder die Anordnung. Bei `CREDENTIAL_IDENTITY_MISMATCH` gibt es
     keinen weiteren Versuch: Ein Vorgang ohne gesendeten Aufruf ist `FAILED`.
   - `REJECTED`: Das Ziel hat durch diesen Aufruf nachweislich nichts geändert, etwa wegen einer Passwortregel. Ist es
     der einzige gesendete Aufruf des Vorgangs, ist er `FAILED`, und PAM lässt die neue Generation vernichten. Ist ein
     früherer ungeklärt, gilt „Ungeklärter Ausgang“.
   - `UNKNOWN`, Zeitüberschreitung, Ausnahme oder Absturz: Es gilt „Ungeklärter Ausgang“.
5. **Neue Generation prüfen.** PAM ruft `check` auf. Ist sie `VALID`, macht PAM sie über `promote` im Speicher zur
   geltenden; ist er nicht erreichbar, wiederholt PAM den Aufruf. Bis er gelingt, können Verbraucher noch die alte
   lesen; PAM meldet den Teilzustand und beginnt Schritt 7 nur bei Verdacht. Weist der Speicher ihn ab, weicht sein
   Stand ab: Das ist `CREDENTIAL_STATE_UNKNOWN`, und eine berechtigte Person klärt es mit dem Betreiber. Danach
   wiederholt PAM `promote`; bleibt es bei der Abweisung, gilt „Aufgeben“. Bei jedem anderen Ergebnis von `check` gilt
   „Ungeklärter Ausgang“.
6. **Verbraucher.** PAM meldet jedem Verbraucher der Regel über die Anwendung die neue Generation, ohne Wert. Bestätigt
   ist er, wenn er sie nach der Meldung nachweislich verwendet und das für genau diesen Vorgang bestätigt. Was für den
   Vermittler einer Sitzung genügt, sagt LH-FA-08.a. Ein Verbraucher, der ausbleibt oder scheitert, ist ein Teilzustand;
   PAM zeigt ihn je Verbraucher und eskaliert ihn.
7. **Alte Generation beenden.** Bei `REPLACES` hat Schritt 4 sie beendet. Bei `PARALLEL` ruft PAM `invalidate` auf,
   sobald alle Verbraucher bestätigt haben, spätestens `maxOverlap` nach gelungenem `promote`.
   - Hat dann ein Verbraucher mit `KEEP_PREVIOUS` nicht bestätigt, bleibt die alte gültig, bis er bestätigt oder eine
     berechtigte Person ihr Ende anordnet; PAM führt sie als verbleibende Exposition. Das gilt auch bei `GRANT_END` und
     `TAKEOVER`.
   - Bei Verdacht wartet PAM auf keinen Verbraucher und auf keine Überlappung.
   - Der Aufruf beendet nur die alte Generation. **Jedes andere** Credential derselben Art außer der neuen beendet er,
     wenn ein Verdacht besteht oder die alte nicht eindeutig ist: PAM kennt sie nicht, der Stand war beim Beginn
     `CREDENTIAL_STATE_UNKNOWN`, seit einem aufgegebenen Vorgang ist keiner abgeschlossen oder mehrere alte können noch
     gelten (`endsAll`). Bei `REPLACES` stellt sich die Frage nicht.
   - Bei `NOT_SENT` wiederholt PAM den Aufruf von selbst, höchstens einmal je `retryInterval`; bei
     `CREDENTIAL_IDENTITY_MISMATCH` bleibt nur das Aufgeben.
   - Sonst entscheidet allein `check`. Gilt die alte noch, gleich ob der Aufruf `REJECTED`, `UNKNOWN` oder `APPLIED`
     meldete, bleibt der Vorgang offen und die alte eskalierte Exposition. PAM prüft weiter; einen weiteren Aufruf
     ordnet eine berechtigte Person an. Er ist sicher, weil er nur einschränkt und die neue Generation ausdrücklich
     ausnimmt.
8. **Abschließen.** Der Vorgang ist `COMPLETED`, wenn ein `check` nach dem letzten Schreibaufruf die neue Generation als
   `VALID` und die alte als `INVALID` zeigt. Mit `endsAll` verlangt es außerdem `others = NONE`; kennt PAM keine alte,
   genügt das an ihrer Stelle. Sonst ist ein weiteres Credential am Konto (`PRESENT`) kein Hindernis; PAM hält es am
   Credential fest (`foreignSince`), eskaliert es und prüft es laufend nach, bis `check` es nicht mehr zeigt. Auch
   `UNDETERMINED` hindert den Abschluss ohne `endsAll` nicht; PAM prüft es danach laufend nach. Mit dem Abschluss lässt
   PAM frühere Generationen vernichten und wiederholt das bis zum Erfolg, auch nach einem Neustart. Offene Bestätigungen
   der Verbraucher bleiben gemeldet.

**Was ein Wechsel nicht beendet:** Laufende Sitzungen, ausgestellte Token und Schlüssel anderer Art können ihn
überleben. PAM führt sie getrennt als Exposition, bis ihr Ende belegt ist (LH-FA-10). Ein Grant ist deshalb nicht allein
durch den Wechsel vollständig entzogen.

**Anlass während eines Vorgangs:** Ein schützender Anlass macht den offenen Vorgang sofort zu einem schützenden, mit
seiner Frist. Ein Verdacht wirkt weiter:

- Ist noch kein `change` gesendet, bricht PAM den Vorgang ab, lässt den vorab erzeugten Wert vernichten und beginnt
  sofort einen neuen.
- Sonst führt PAM den Vorgang ohne Warten auf Verbraucher zu Ende. Ist `invalidate` schon ohne `endsAll` gesendet, ruft
  PAM es einmal von selbst mit `endsAll` auf. Weil sein Wert vor der Meldung entstand, folgt danach ein zweiter Wechsel
  von selbst, auch wenn der erste gescheitert ist.

**Abbruch:** Solange kein `change` gesendet ist, kann eine berechtigte, nicht begünstigte Person den Vorgang abbrechen.
Er ist `FAILED`, PAM lässt die neue Generation vernichten, und der Anlass bleibt offen.

**Ungeklärter Ausgang:** Der Vorgang ist `UNRESOLVED` (`CREDENTIAL_ROTATION_UNRESOLVED`). PAM sendet von selbst keinen
Schreibaufruf und wiederholt nur `check`:

| Neue Generation | Solange ein Aufruf noch wirken kann | Danach, mit einem neu begonnenen `check` |
|---|---|---|
| `VALID` | weiter mit Schritt 5 | weiter mit Schritt 5 |
| `INVALID` | bleibt `UNRESOLVED` | `FAILED`; PAM lässt die neue Generation vernichten. Gilt auch die alte nicht oder ist sie unbekannt, ist das `CREDENTIAL_STATE_UNKNOWN` und wird sofort eskaliert |
| `UNDETERMINED` | bleibt `UNRESOLVED` | bleibt `UNRESOLVED`, bis `check` ein Ergebnis zeigt oder der Vorgang aufgegeben wird |
| Konto fehlt | bleibt `UNRESOLVED` | `FAILED`; ob damit der Zugang endet, folgt den Regeln zur verbleibenden Exposition |

- **Wann ein Aufruf nicht mehr wirken kann:** Nach `deadline` sendet der Adapter nichts mehr. `lateUntil` ist `deadline`
  zuzüglich der nachgewiesenen Frist `lateEffectBound` (`SPEC-043`). Fehlt sie, endet die Zeit erst, wenn zwei nicht
  begünstigte Personen `PROCESS_ENDED` feststellen (`SPEC-039`, „Fehlen im Ziel feststellen“ in LH-FA-18.a). Das gilt
  auch nach `APPLIED`, denn die Wirkung kann im Ziel verzögert sichtbar werden. Hat ein Vorgang nur einen `change`
  gesendet und zeigt `check` seine Wirkung, wirkt dieser nicht noch einmal.
- **Fortsetzen mit derselben Generation:** Eine berechtigte Person kann `change` für denselben Vorgang erneut anordnen,
  wenn das Ziel den Wert ersetzt und `REPEAT` nachgewiesen ist. Das ist sicher, weil beide Aufrufe denselben Wert
  setzen.
- **Folgewechsel:** Eine andere Generation setzt PAM nie, solange ein früherer Aufruf dieses Credentials noch wirken
  kann, auch nach `COMPLETED`; er könnte sie sonst überschreiben. Das gilt auch bei Verdacht; PAM eskaliert dann sofort.

**Aufgeben:** Außer nach einem Restore (Nr. 3) gibt PAM keinen Vorgang von selbst auf. Einen Vorgang nach dem ersten
`change`, der sich nicht abschließen lässt, beenden zwei verschiedene, nicht begünstigte Personen. Das gilt, wenn sich
sein Ausgang nicht prüfen lässt, wenn Nachweise fehlen und auch, wenn `check` ein Ergebnis zeigt, das keinen Abschluss
trägt: Das Ziel beendet die alte Generation nicht, der Speicher weist `promote` ab, oder die neue Generation gilt nicht
mehr. Beide bestätigen das Aufgeben (`SPEC-039`, `PROCESS_ABANDONED`). Kann noch ein Aufruf wirken, stellen sie im
selben Schritt auch `PROCESS_ENDED` fest. `PROCESS_ENDED` allein gibt nichts auf: Es beendet nur die Wartezeit, und
danach entscheidet ein neu begonnener `check`.

- PAM versucht vorher `check` und zeigt beiden das Ergebnis. Trägt es den Abschluss oder `FAILED`, gilt dieses, und ein
  Aufgeben ist nicht nötig.
- Danach ist der Vorgang `ABANDONED`. Das ist kein Erfolg: Jede Generation außer der zuletzt als `VALID` beobachteten
  neuen bleibt eskalierte Exposition, der Stand ist `CREDENTIAL_STATE_UNKNOWN`, und alle Werte bleiben im Speicher, bis
  ein späterer Wechsel abgeschlossen ist.
- Einen neuen Wechsel ordnet danach eine berechtigte Person an. Ist ein Verdacht offen, für den PAM noch keinen begonnen
  hat, beginnt es ihn von selbst.
- PAM prüft laufend nach, ob die zuletzt geltende Generation noch gilt. Zeigt sich doch noch eine Wirkung des
  aufgegebenen Vorgangs, ist `PROCESS_ENDED` widerlegt (`REFUTED`). Der Vorgang bleibt `ABANDONED`, seine Aufrufe gelten
  aber wieder als solche, die noch wirken können: Der Stand ist `CREDENTIAL_STATE_UNKNOWN`, und PAM setzt keine weitere
  Generation, bis zwei Personen neu festgestellt haben.

**Neue Generation gilt nicht mehr:** Zeigt `check` sie nach dem ersten `VALID` nicht mehr als `VALID`, etwa weil jemand
das Passwort im Ziel von Hand geändert hat, ist der Vorgang `UNRESOLVED`. PAM lässt sie nicht vernichten und setzt ihn
nicht auf `FAILED`; die Tabelle gilt nur bis zum ersten `VALID`, außer „Konto fehlt“, das in jedem Zustand gilt. Zeigt
`check` sie wieder als `VALID`, geht es im früheren Schritt weiter, sonst bleibt das Aufgeben. Nach dem Abschluss ist
`INVALID` der Stand `CREDENTIAL_STATE_UNKNOWN`, und eine berechtigte Person ordnet einen neuen Wechsel an.
`UNDETERMINED` ändert den Stand nicht: PAM gibt das Credential so lange nicht heraus, prüft mindestens einmal je
`retryInterval` erneut und eskaliert, wenn es nach `completionTime` anhält. Ist die Regel zurückgezogen, gelten die
Werte ihrer letzten Fassung.

**Laufend nachprüfen:** PAM prüft jede geltende Generation mit `check` mindestens einmal je `maxEnvironmentAge`
(`SPEC-018`) nach, auch nach einem gewöhnlichen Abschluss. Für ein deaktiviertes Konto gilt der nächste Absatz. Einen
offenen Vorgang, der auf ein Prüfergebnis wartet, prüft es mindestens einmal je `retryInterval` (`SPEC-044`). Beides
hängt an keinem Bestandslauf der BLF und gilt damit auch an Bindungen ohne BLF-Anteil.

**Planmäßig deaktiviertes Konto:** Solange die BLF ein Konto verifiziert als deaktiviert führt, etwa nach dem letzten
Grant (`onLastDemand = DISABLE`), kann sich niemand anmelden, und `check` zeigt dort `UNDETERMINED`.

- **Schreiben nur mit Nachweis.** Ist nachgewiesen, dass `CHANGE`, bei `PARALLEL` auch `INVALIDATE`, ein deaktiviertes
  Konto deaktiviert lässt (`SPEC-043`, `keepsDisabled`), läuft ein Vorgang wie sonst; bei `REPLACES` ist der alte Wert
  beim nächsten Aktivieren dann möglichst schon ersetzt. Ohne den Nachweis sendet PAM keinen Schreibaufruf, sobald der
  Sollzustand das Deaktivieren verlangt, auch wenn die BLF es noch nicht verifiziert hat, bis das Konto wieder
  verifiziert aktiv ist. Das Deaktivieren hält PAM dafür nie auf. Kann dann noch ein früherer Aufruf wirken, beginnt PAM
  einen Bestandslauf, sobald die Antwort da oder `deadline` erreicht ist und die BLF das Deaktivieren verifiziert hat,
  und bei bekannter `lateEffectBound` einen weiteren nach `lateUntil`. Zeigt einer das Konto aktiv, eskaliert PAM, und
  es gilt „Abweichungen“ (LH-FA-18.a). Lehnt das Ziel den Aufruf ab, gilt Schritt 4; nach dem Aktivieren darf PAM für
  den Anlass noch einmal von selbst beginnen.
- **Prüfen wartet.** Ein Vorgang, dem nur das Ergebnis von `check` fehlt, wartet bis zum Aktivieren, ebenso Nr. 3 des
  Restores. Aufgeben bleibt möglich, etwa um die Regel zurückzuziehen oder die Bindung stillzulegen. Eine Generation
  ohne offenen Vorgang prüft PAM nicht nach.
- **Eskalation.** Der alte Wert bleibt verbleibende Exposition. Ist ein schützender Anlass offen, eskaliert PAM ihn
  einmal, spätestens `maxEscalationTime` nach der Frist des Anlasses (`SPEC-051`, `dueBy`), mit dem Hinweis, dass das
  Konto deaktiviert ist und der Abschluss nach dem Aktivieren folgt; das gilt mit und ohne begonnenen Vorgang und für
  jeden neuen Verdacht. Er bleibt danach sichtbar. Weitere Eskalationen und die Meldung als überfällig entfallen bis zum
  Aktivieren; die Frist des Vorgangs verlängert sich um die Wartezeit, die des Anlasses nicht.
- **Nach dem Aktivieren** prüft PAM sofort und gibt nichts heraus, bis `check` die Generation als `VALID` zeigt. Zeigt
  der erste `check` die alte nicht als beendet, eskaliert PAM bei einem schützenden Anlass sofort. Bei `PARALLEL` gilt
  die alte wie sonst weiter, bis Schritt 7 sie beendet.
- **Ist das Konto wieder aktiv, obwohl die BLF es als deaktiviert verifiziert hatte und der Sollzustand das weiter
  verlangt,** wartet das Prüfen nicht mehr, und PAM eskaliert ohne Einschränkung, sobald es das sieht. Das Schreibverbot
  ohne `keepsDisabled` gilt weiter.

**Nachweise eines begonnenen Vorgangs:** Für `change` zählen die Nachweise und die Fassung der Konfiguration, unter
denen der Vorgang begann. `check` und `invalidate` laufen auch mit den jetzt freigegebenen, auch nach einem Wechsel der
Adapterversion oder einer Nachfolge, wenn der Adapter dieselbe Kennung am Konto liest. Sonst bleibt der Vorgang stehen,
bis er aufgegeben wird.

**Bezug zu Grants:** Braucht ein Grant ein nutzbares Credential, ist er erst bereit, wenn ein abgeschlossener Wechsel
den Anlass `INITIAL` erfüllt hat, gleich mit welchem Anlass er begann. Während eines Vorgangs gibt PAM das Credential
nicht heraus; ist die neue Generation im Speicher geltend und besteht kein Verdacht, darf es diese herausgeben. In jedem
Fall muss der letzte `check` die herausgegebene als `VALID` zeigen. Bei `CREDENTIAL_STATE_UNKNOWN` und solange ein
Verdacht offen ist, gibt es nichts heraus, auch ohne offenen Vorgang.

**Neustart:** Einen Vorgang mit gesendetem Aufruf ohne festgehaltene Antwort behandelt PAM wie nach `UNKNOWN`. In jedem
anderen Zustand setzt es nach erneuter Prüfung (Schritt 1) fort.

**Restore:** Für jedes Credential eines wiederhergestellten Mandanten (LH-FA-18.a, „Restore“) gilt in dieser
Reihenfolge:

1. **Anhalten.** PAM gibt es nicht heraus und sendet weder `change` noch `invalidate`, bis kein Aufruf aus der
   verlorenen Zeit mehr wirken kann: `lateEffectBound` nach dem Restore, ohne diese Frist erst nach `PROCESS_ENDED` für
   dieses Credential.
2. **Vergleichen.** PAM liest die Generationen im Speicher (`find`). Ist er nicht lesbar, wartet es. Fehlt dort eine
   Generation, die PAM als gesichert kennt (`preparedAt`), ist der Stand `CREDENTIAL_STATE_UNKNOWN`.
3. **Maßgebliche Generation bestimmen.** PAM prüft jede nicht vernichtete Generation mit `check`, von der höchsten
   abwärts, bis eine `VALID` ist. Sie ist die maßgebliche, jede niedrigere gilt als alte. Bis das feststeht, ruht jeder
   offene Vorgang: PAM beendet keinen, bildet keinen nach und lässt nichts vernichten.
   - **Eine höhere als die gültige ist `UNDETERMINED`, oder keine ist `VALID` und mindestens eine `UNDETERMINED`:** PAM
     wiederholt Nr. 3 mindestens einmal je `retryInterval`, ohne Regel je `maxEnvironmentAge`, und eskaliert. Bleibt es
     dabei, geben zwei nicht begünstigte Personen auf wie unter „Aufgeben“. Damit enden alle offenen Vorgänge des
     Credentials als `ABANDONED`, der Stand ist `CREDENTIAL_STATE_UNKNOWN`, und es gilt Nr. 5. Bei `REPLACES` entfällt
     das, sobald eine niedrigere `VALID` ist: Dann gilt jede höhere nicht.
   - **Jede ist `INVALID`, der Speicher hat keine mehr oder die maßgebliche ist niedriger als die im Speicher geltende
     (`CURRENT`):** Der Stand ist `CREDENTIAL_STATE_UNKNOWN`. PAM lässt nichts vernichten, jeder offene Vorgang endet
     als `FAILED`, und es gilt Nr. 5.
   - **Sonst** enden offene Vorgänge zu höheren Generationen als `FAILED`, auch einer, dessen Generation noch nicht
     gesichert war, und PAM lässt die höheren vernichten. Offene Vorgänge zu niedrigeren enden als `ABANDONED`; eine
     Person braucht es dafür nicht, weil PAM ihre Werte nicht vernichtet und der maßgebliche Vorgang sie beendet.
   - **Hat weder der Speicher noch PAM je eine Generation gesichert,** ist nichts unbekannt: Ein offener Vorgang endet
     als `FAILED`, und PAM beginnt für seinen Anlass neu.
   - **Fehlt das Konto,** gilt die Zeile „Konto fehlt“.

   Offene Anlässe bleiben am Credential. Für einen, dessen Vorgang hier endet, darf PAM noch einmal von selbst beginnen,
   außer bei `CREDENTIAL_STATE_UNKNOWN`.
4. **Vorgang fortsetzen.** Ist der Vorgang der maßgeblichen Generation offen, ist er `UNRESOLVED`. Kennt PAM ihn nicht,
   bildet es ihn mit der `operationId` aus dem Speicher als `UNRESOLVED` nach, mit dem Anlass `TAKEOVER`, der jetzt
   geltenden Regel und den jetzt freigegebenen Nachweisen. Fehlt eine geltende Regel, ist der Stand
   `CREDENTIAL_STATE_UNKNOWN`, bis eine freigegeben ist; dann bildet PAM ihn nach. Danach gelten „Ungeklärter Ausgang“
   und die Schritte 5 bis 8, also auch `promote` und das Beenden der alten. Ist er in PAM schon `COMPLETED`, bleibt er
   es; ist er anders beendet, ist der Stand `CREDENTIAL_STATE_UNKNOWN`.
5. **Ausweg.** Bei `CREDENTIAL_STATE_UNKNOWN` ordnet eine berechtigte Person einen neuen Wechsel an. Seine Nummer liegt
   über jeder, die PAM oder der Speicher kennt; eindeutig ist eine Generation erst zusammen mit ihrer `operationId`.

Eine Verdachtsmeldung, die mit dem Restore verloren ging, ist Teil der äußeren Nachweise (LH-FA-18.a, „Restore“).

**Stilllegung und Nachfolge:** Offen ist ein Vorgang, solange er weder `COMPLETED` noch `FAILED` noch `ABANDONED` ist,
und danach, solange einer seiner Aufrufe noch wirken kann. Für offene gelten die Regeln der LH-FA-18.b zu Vorgängen des
Wegs `PAM`. Bei einer Nachfolge gehen die Credentials auf die neue Bindung über. Deren Regeln müssen dieselben Konten
mit demselben Speicher erfassen und vor der Freigabe der Nachfolge vorliegen; sonst gilt „Neuaufbau“, bei einem
dauerhaft gesperrten Adapter „Mit Rest stilllegen“ (LH-FA-18.b).

**Frist:** Ein Vorgang ist überfällig nach `completionTime` der Regel, mit schützendem Anlass nach `maxRevocationTime`
ab dessen Entstehen, falls das früher ist. PAM meldet `CREDENTIAL_ROTATION_OVERDUE` und eskaliert spätestens nach
`maxEscalationTime` (`SPEC-018`). Das gilt auch für einen Anlass, zu dem kein Vorgang begonnen hat.

**Personen:** Jede Handlung verlangt eine eigene Berechtigung. „Begünstigt“ gilt wie unter „Fehlen im Ziel feststellen“
(LH-FA-18.a).

| Handlung | Personen | Begünstigte |
|---|---|---|
| Wechselregel freigeben, auch mit Aufnahme eines vorhandenen Kontos ohne BLF-Anteil | zwei verschiedene | dürfen vorlegen, nicht freigeben; ebenso, wer einem Verbraucher zugeordnet ist, und auslösende Personen einer Notfallregel dafür |
| Wechselregel zurückziehen | zwei verschiedene | wie beim Freigeben; auslösende Personen einer Notfallregel dafür dürfen es auch nicht vorlegen |
| Verdacht melden | eine | zulässig |
| Vorgang vor dem ersten `change` abbrechen | eine | ausgeschlossen, denn der alte Wert gilt weiter |
| `change` mit derselben Generation fortsetzen | eine | zulässig |
| Ende der alten Generation anordnen, auch einen weiteren Versuch | eine | zulässig |
| Neuen Wechsel anordnen | eine | zulässig |
| Abweichenden Stand des Speichers mit dem Betreiber klären | eine | zulässig |
| Vorgang aufgeben oder `PROCESS_ENDED` feststellen | zwei verschiedene | ausgeschlossen |

Wo Begünstigte zulässig sind, erfährt niemand dadurch einen Wert, und kein alter gilt wieder. Allein das Fortsetzen kann
den Folgewechsel verzögern, weil die Wartezeit neu beginnt; der alte Wert bleibt so lange eskalierte Exposition. Ein
Verstoß ist `FOUR_EYES_VIOLATION`.

**Audit:** PAM hält Anlass, Konto, Generationen, handelnde Person oder technische Identität, jeden Zustandswechsel und
jedes Prüfergebnis fest, nie einen Wert und nie eine Referenz.

### LH-FA-08.a — Vermittelte Sitzung

Das Verfahren, mit dem PAM eine Sitzung über einen externen **Vermittler** zulässt, beobachtet und beendet, etwa über
ein SSH- oder RDP-Gateway. Der Vermittler verbindet den Empfänger mit dem Ziel; PAM vermittelt nicht selbst und
speichert keine Sitzungsinhalte. Das Verfahren ist auch der Weg für einen Grant, der die Offenlegung des Credentials
verbietet.

**Begriffe:** Eine **Zulassung** erlaubt dem Empfänger genau eine Sitzung (`SPEC-066`). Eine **Sitzung** ist, was PAM
beim Vermittler beobachtet (`SPEC-067`). **Empfänger** ist wie in LH-FA-06.a eine Person oder ein Workload.
**Zielkonto** ist das Konto, mit dem der Vermittler ihn am Ziel anmeldet; es ist die Ressource selbst oder ein in der
Regel dafür genanntes Konto, auch an einer anderen Bindung desselben Mandanten.

**Grundsätze:**

- **Kein Geheimnis beim Empfänger.** Die Zulassung ist an seine Identität gebunden. Er meldet sich beim Vermittler
  selbst an; PAM gibt weder ein Credential noch ein Ticket aus, das allein durch seinen Besitz Zugang gibt.
- **Der Vermittler holt das Credential des Zielkontos selbst.** Über PAM läuft der Wert nicht. Bei einem verwalteten
  Credential ist er dafür Verbraucher der Wechselregel (`SPEC-044`). Eine neue Generation bestätigt er, sobald er sie
  abgerufen und mit einer eigenen Anmeldung ohne Empfänger geprüft hat. Holt er den Wert für jede Sitzung neu und behält
  ihn nicht, genügt der Abruf.
- **Eine Zulassung, eine Sitzung.** Nach einem Abbruch der Verbindung braucht der Empfänger eine neue.
- **Kein Sollzustand.** PAM eröffnet nie eine Sitzung neu, weil eine fehlt oder beendet ist.
- **Zulassen verlangt Beenden.** PAM lässt nur Sitzungen zu, die es beobachten und beenden kann.
- **Beendet nur durch Beobachtung.** Die Antwort des Vermittlers auf das Beenden genügt nicht.

**Grenze:** PAM sieht nur, was der Vermittler meldet. Einen Zugang an ihm vorbei erkennt es nicht; deshalb verlangt eine
zwingend vermittelte Sitzung den Nachweis `EXCLUSIVE_SESSION_PATH`. Was der Empfänger in der Sitzung angelegt oder
gestartet hat, kann ihr Ende überleben.

**Sitzungsregel:** Jede Zulassung verlangt eine freigegebene Regel (`SPEC-065`), die Ressource, Zielkonto und
Operationen erfasst. Freigeben verlangt zwei verschiedene Personen: Eine legt vor, eine andere gibt frei. Die
freigebende ist an keiner erfassten Ressource und keinem Zielkonto begünstigt („Fehlen im Ziel feststellen“, LH-FA-18.a)
und von keiner Notfallregel dafür als auslösende Person genannt (LH-FA-09.a, „Andere Regeln“); sonst ist das
`FOUR_EYES_VIOLATION`. Beide sehen, was bei einem Ausfall der Aufzeichnung geschieht. Zurückziehen darf eine Person
allein, auch eine begünstigte, denn es beendet nur neue Zulassungen. Bis `authorize` muss die Fassung, unter der eine
Zulassung begann, die geltende sein; danach gelten ihre Vorgaben für die Zulassung und ihre Sitzung bis zu deren Ende
weiter. Ruht eine Sitzungsregel nach einer Überprüfung, gilt LH-FA-15.a, „Ruhen“.

**Schritte:**

1. **Anfordern.** Der Empfänger fordert über die Anwendung mit einer eigenen `requestId` an und nennt Grant, Ressource,
   Zielkonto, Operationen und Zweck. Eine schon bekannte `requestId` liefert nur den Stand ihrer Zulassung, solange sie
   `OPEN` ist auch den Ort der Anmeldung. Weicht der Inhalt ab, weist PAM sie ab.
2. **Prüfen.** Schlägt eine Prüfung fehl, lässt PAM nichts zu:
   - Wer anfordert, ist selbst der Empfänger, und Grant und Anmeldung oder Workload-Nachweis erfüllen dieselben
     Bedingungen wie in LH-FA-06.a, Schritt 2 (`SESSION_DENIED`; `GRANT_NOT_READY` wie dort).
   - Der Grant erfasst Ressource, Zielkonto und jede genannte Operation, und der Vermittler oder das Ziel begrenzt die
     Sitzung nachweislich darauf (`OPERATION_RESTRICTION`). Sonst ist es `GRANT_CONDITION_NOT_ENFORCED`.
   - Jede weitere Bedingung des Grants ist durchgesetzt, auch das Verbot der Offenlegung (`NO_CREDENTIAL_DISCLOSURE`).
     Verlangt er ein hartes Ende, beendet der Vermittler oder das Ziel auch eine laufende Sitzung ohne PAM
     (`ABSOLUTE_EXPIRY`). Sonst ist es `GRANT_CONDITION_NOT_ENFORCED`.
   - Verlangen Grant oder Regel eine Aufzeichnung, ist `SESSION_RECORDING` nachgewiesen, kein Ausfall offen
     (`SESSION_RECORDING_LOST`), und die Regel nennt `recordingProtection` (sonst `GRANT_CONDITION_NOT_ENFORCED`).
   - Verlangen Grant oder Regel den alleinigen Weg, gilt „Alleiniger Weg“.
   - Die Bindung ist in PAM und in der BLF `ACTIVE`, ohne Freigabesperre, der Adapter ist zugelassen, die Zielumgebung
     eben gelesen, und `SESSION_AUTHORIZATION`, `SESSION_OBSERVATION` und `SESSION_TERMINATION` sind für die Klasse
     nachgewiesen.
   - Das letzte vollständige `observe` der Adapterinstanz ist nicht älter als `maxObservationGap`, sonst
     `SESSION_OBSERVATION_LOST`. PAM holt es bei Bedarf nach.
   - Der Empfänger hat an der Ressource weniger offene Zulassungen und Sitzungen, als `maxParallel` der Regel erlaubt
     (`SESSION_DENIED`).
3. **Festhalten.** PAM hält `AUTHORIZING` mit `deadline`, `openUntil` und `notAfter` und das Audit-Ereignis dauerhaft
   fest. Prüfung und Festhalten sind eine unteilbare Einheit, sodass gleichzeitige Anforderungen `maxParallel` nicht
   überschreiten. `openUntil` ist das Ende der Zeit, in der die Sitzung beginnen darf. `notAfter` ist ihr absolutes
   Ende, höchstens `maxSessionTime` nach der Zulassung. Beide liegen nicht nach dem Ende des Grants und berücksichtigen
   `maxClockSkew`.
4. **Zulassen.** PAM ruft `authorize` höchstens einmal je Zulassung auf.
   - `AUTHORIZED` vor `deadline`: PAM wiederholt die Prüfungen aus Schritt 2 an seinen eigenen Daten, außer der
     geltenden Fassung der Regel und `maxParallel`, und hält in derselben unteilbaren Einheit `OPEN` fest. Erst dann
     nennt es dem Empfänger, wo er sich beim Vermittler anmeldet. Schlägt eine Prüfung fehl, hält es `WITHDRAWING` mit
     der `admissionId` fest, zieht die Zulassung zurück und nennt keinen Ort.
   - Eine Antwort nach `deadline` ändert den Zustand nicht; ihre `admissionId` nutzt PAM für die Klärung.
   - `NOT_SENT` und `REJECTED`: Es entstand nichts; sie ist `FAILED`.
   - `UNKNOWN`, Ausnahme oder Zeitüberschreitung: Es gilt „Ungeklärte Zulassung“.
5. **Beobachten.** Solange für die Adapterinstanz eine Regel gilt oder eine Zulassung oder Sitzung offen ist, liest PAM
   Zulassungen und Sitzungen mindestens einmal je `observationInterval`. Beginnt die Sitzung, ist die Zulassung `USED`.
   Beginnt bis `openUntil` keine, zieht PAM sie zurück. Was `observe` danach bedeutet, sagt „Ende einer Zulassung“. Aus
   dem Fehlen einer Zulassung oder Sitzung schließt PAM nur dann etwas, wenn das `observe` begann, nachdem PAM ihren
   jetzigen Zustand festgehalten und sie zuletzt beobachtet hatte.
6. **Beenden.** Endet die Sitzung von selbst, hält PAM Ende und Aufzeichnungsreferenz fest. Sonst gilt „Sitzung
   beenden“.

**Ende einer Zulassung:** Offen ist sie, solange sie noch einen Beginn erlaubt oder das ungeklärt ist.

- `USED` und `CLOSED` in der Antwort von `observe` belegen, dass keine weitere Sitzung mit ihr beginnen kann. Bei
  `CLOSED` ohne Sitzung ist sie `EXPIRED`, wenn `openUntil` vergangen ist, sonst `WITHDRAWN`.
- Zeigt `observe` nach dem Zurückziehen `USED`, ist sie `USED`, und PAM beendet die Sitzung.
- Fehlt sie in einem vollständigen `observe`, obwohl PAM ihre `admissionId` kennt und sie noch offen führt, gilt sie als
  `CLOSED`, denn der Vermittler lässt nur auf eine vorhandene hin zu. Liegt das vorige vollständige `observe` länger als
  `retention` (`SPEC-068`) zurück, kann unbemerkt eine Sitzung gelaufen sein: Dann ist sie `USED`, und PAM führt unter
  ihrer `operationId` eine Sitzung als `MISSING`. Dasselbe gilt für eine `USED` Zulassung, zu der weder `observe` noch
  PAM selbst eine Sitzung kennt.

**Ungeklärte Zulassung:** Sie ist `UNRESOLVED` (`SESSION_ADMISSION_UNRESOLVED`), und PAM ruft `authorize` dafür nie
wieder auf. Es sucht mit `observe` nach ihrer `operationId`, mindestens einmal je `observationInterval`.

- Findet es die Zulassung oder ihre Sitzung und gelten Grant und Prüfungen noch, ist sie `OPEN` oder `USED`; sonst zieht
  PAM sie zurück und beendet die Sitzung.
- Findet es nichts, bleibt sie `UNRESOLVED`, bis kein Aufruf mehr wirken kann: nach `deadline` zuzüglich der
  nachgewiesenen Frist `lateEffectBound` (`SPEC-068`), ohne sie erst nach `PROCESS_ENDED` durch zwei nicht begünstigte
  Personen (`SPEC-039`). Zeigt dann ein neu begonnenes `observe` mit `complete = true` nichts, ist sie `FAILED`; lag
  seit dem Aufruf irgendwann mehr als `retention` ohne vollständige Abfrage, auch vor der ersten, gilt wie oben `USED`
  mit einer Sitzung `MISSING`. PAM eskaliert spätestens nach `maxEscalationTime` (`SPEC-018`).

**Sitzung beenden:** PAM beendet, wenn der Grant endet, widerrufen oder eingeschränkt wird, `notAfter` erreicht ist, die
Aufzeichnung nach der Regel das verlangt oder eine berechtigte Person es anordnet. Das läuft wie ein Entzug auch unter
einer Freigabesperre.

1. PAM zieht zuerst jede offene Zulassung zurück (`withdraw`), damit keine neue Sitzung mehr beginnt.
2. Danach beendet es jede Sitzung (`terminate`). Beide Aufrufe schränken nur ein und sind nachweislich wiederholbar; PAM
   wiederholt sie mindestens einmal je `observationInterval`.
3. Ist nach einem danach begonnenen `observe` die Zulassung nicht mehr offen und jede Sitzung daraus `ENDED`, ist der
   Zugang beendet. Bis dahin ist er verbleibende Exposition. Nach `maxRevocationTime` eskaliert PAM (`SPEC-018`).

Ordnet eine Person das Ende an, zeigt PAM ihr, dass der Empfänger mit gültigem Grant eine neue Zulassung anfordern kann.
Soll der Zugang enden, widerruft sie den Grant.

**Fehlende Sitzung:** Zeigt ein vollständiges `observe` eine bisher laufende Sitzung nicht mehr, ist das kein Beleg für
ihr Ende. Sie ist `MISSING` (`SESSION_MISSING`) und bleibt Exposition, bis `observe` ihr Ende zeigt oder zwei nicht
begünstigte Personen `EXPOSURE_END` feststellen (`SPEC-039`). Mit der zweiten Feststellung ist sie `ENDED`. Zeigt
`observe` sie ohne solche Feststellungen wieder als laufend, ist sie wieder `ACTIVE`; war ihr Ende schon fällig oder
angeordnet, ist sie `TERMINATING`, und PAM beendet sie weiter. PAM eröffnet sie nicht neu.

**Beobachtung fällt aus:** Liegt das letzte vollständige `observe` einer Adapterinstanz länger als `maxObservationGap`
der Regel zurück, lässt PAM an deren Ressourcen nichts zu, führt laufende Sitzungen und offene Zulassungen als
unbekannte Exposition und eskaliert (`SESSION_OBSERVATION_LOST`). Das endet mit dem nächsten vollständigen `observe`.
Kehrt der Vermittler nicht zurück, endet die Exposition einzeln durch zwei nicht begünstigte Personen (`SPEC-039`): eine
Sitzung mit `EXPOSURE_END`, sie ist dann `ENDED`; eine offene Zulassung erst mit `PROCESS_ENDED` und danach
`EXPOSURE_END`, sie ist dann `WITHDRAWN`. Zeigt `observe` sie später doch als offen oder laufend, setzt PAM die
Feststellungen auf `REFUTED`, führt Zulassung und Sitzung wieder, zieht die Zulassung zurück und beendet die Sitzung.
Das gilt auch, wenn das Ende einer `MISSING` Sitzung festgestellt war.

Gelten für eine Klasse oder Adapterinstanz mehrere Regeln, zählt für das gemeinsame Beobachten der kleinste Wert von
`observationInterval` und für den Stand des Aufzeichnungsdienstes der kleinste von `maxObservationGap`. Fassungen mit
offenen Zulassungen oder Sitzungen zählen mit.

**Aufzeichnung:** Ob sie verlangt ist, hält PAM an der Zulassung fest (`recordingRequired`). Sie ist an Bindung und
Klasse ausgefallen (`SESSION_RECORDING_LOST`), wenn eines davon zutrifft:

- `observe` meldet für eine Sitzung mit verlangter Aufzeichnung `NONE` oder `INTERRUPTED`.
- `observe` meldet den Aufzeichnungsdienst der Klasse als `INTERRUPTED`; das gilt auch ohne laufende Sitzung.
- PAM kann den Stand des Dienstes oder einer solchen Sitzung länger als `maxObservationGap` nicht bestimmen.

PAM hält den Ausfall dauerhaft fest (`SPEC-067`), sodass er einen Neustart übersteht. Er endet, wenn eine neue Lesung
der Zielumgebung `SESSION_RECORDING` weiter deckt und ein danach begonnenes `observe` den Dienst als `WORKING` und keine
laufende Sitzung mit verlangter, aber fehlender Aufzeichnung zeigt. Bis dahin gilt:

- **Neue Zulassungen** mit verlangter Aufzeichnung gibt es an Bindung und Klasse nicht. Offene zieht PAM zurück.
- **Laufende Sitzungen** mit verlangter Aufzeichnung, die nicht nachweislich weiter aufgezeichnet werden, behandelt PAM
  nach `onRecordingLoss` der Regel: `TERMINATE` beendet sie sofort; das gilt auch, wenn nur der Grant die Aufzeichnung
  verlangt. `LIMIT` lässt sie ohne Aufzeichnung höchstens die dort genannte Zeit weiterlaufen, nie über `notAfter`
  hinaus; das verlangt in der Regel eine Begründung, und PAM beendet sie danach. Kehrt die Aufzeichnung vorher zurück,
  läuft die Sitzung weiter; mehrere Ausfälle derselben Sitzung zählen zusammen.
- Die Lücke bleibt am Eintrag der Sitzung sichtbar, auch nach deren Ende, und PAM meldet sie. Ist das Beenden nicht
  bestätigt, gilt „Sitzung beenden“, Nr. 3.

**Alleiniger Weg:** Verlangt der Grant, dass der Zugang nur über den Vermittler möglich ist, lässt PAM nur unter einer
Regel mit `exclusivePath` zu. Für diese gilt:

- `EXCLUSIVE_SESSION_PATH` ist für Klasse und Operationen nachgewiesen.
- Das Credential des Zielkontos ist verwaltet, oder der Vermittler erzeugt es je Sitzung selbst und macht es danach
  ungültig; Letzteres belegt der Nachweis für `EXCLUSIVE_SESSION_PATH`.
- PAM gibt das Credential dieses Zielkontos niemandem heraus: Eine Herausgaberegel und eine Sitzungsregel mit
  `exclusivePath` erfassen nie dasselbe Konto. PAM vergleicht das über alle Bindungen des Mandanten und weist die
  spätere bei der Freigabe ab. Für Zielkonten, die keine Ressource von PAM sind, kann es nicht vergleichen: Beim
  Freigeben jeder der beiden Regeln zeigt es solche Konten samt Namen an, und wer freigibt, bestätigt, dass es andere
  sind (`confirmedDistinct`). Nimmt eine Herausgaberegel mit leerem `resourceKeys` später ein weiteres Konto auf,
  solange eine Sitzungsregel mit `exclusivePath` solche Zielkonten nennt, gibt PAM dieses Konto erst nach der Freigabe
  einer neuen Fassung der Herausgaberegel heraus. Das gilt auch, solange unter einer zurückgezogenen oder abgelösten
  Fassung noch eine Zulassung oder Sitzung offen ist.
- Niemand außer dem Vermittler kann eine Generation kennen, die im Ziel noch gelten kann, auch keine abgelöste, weder
  ein früherer Empfänger noch ein Unbekannter nach einem Restore (`unknownHolders`, `SPEC-051`) noch ein anderer
  Verbraucher.

Sonst lässt PAM nichts zu (`SESSION_PATH_NOT_EXCLUSIVE`). Entfällt eine Bedingung während einer Sitzung, meldet PAM das
als Exposition und eskaliert es; neue Zulassungen gibt es bis zur Klärung nicht.

**Nicht zugelassene Sitzung:** Beobachtet PAM im Bereich der Bindung eine Sitzung ohne eigene Zulassung oder eine, deren
Identität, Ressource oder Zielkonto von ihrer Zulassung abweicht, meldet und eskaliert es sie als Exposition
(`SESSION_UNAUTHORIZED`). Es beendet sie von selbst nur, wenn eine Regel für die Ressource das mit `unknownSessions =
TERMINATE` verlangt; sonst ordnet eine berechtigte Person das Ende an. PAM zeigt ihr Identität und Zielkonto, soweit
bekannt. Eine Sitzung, die der Adapter einer anderen Installation zuordnet, beendet PAM nie von selbst.

**Wechsel des Credentials:** Ein Wechsel (LH-FA-07.a) beendet eine laufende Sitzung nicht. Der Empfänger kennt den Wert
nicht; das Ende seines Grants löst deshalb kein `GRANT_END` aus. Eine laufende Sitzung zählt aber als Verwendung des
Werts ihres Zielkontos, auf die `DUE` wartet.

**Ausfall und Neustart:** Maßgeblich ist `deadline`, nicht der Neustart. Ist sie ohne Ergebnis vergangen, setzt jeder
Prozess der Installation den Zustand: aus `AUTHORIZING` wird `UNRESOLVED`, aus `CHECKING` `FAILED`. Fällt PAM aus, endet
eine laufende Sitzung nur dann an `notAfter`, wenn `ABSOLUTE_EXPIRY` nachgewiesen ist; ohne diesen Nachweis beendet PAM
sie nach dem Neustart.

**Restore:** Für jeden wiederhergestellten Mandanten (LH-FA-18.a, „Restore“) gilt je Klasse mit Sitzungen; bis es
abgeschlossen ist, lässt PAM dort nichts zu:

1. Jede in der Sicherung nicht beendete Zulassung gilt als verbraucht, bis das erste vollständige `observe` nach dem
   Restore vorliegt. Danach gilt „Ende einer Zulassung“.
2. PAM liest sofort alle Zulassungen und Sitzungen der Adapterinstanz und vergleicht sie mit den Einträgen aller ihrer
   Bindungen. Eine, die PAM ausgegeben hat, behält es nur, wenn äußere Nachweise den gültigen Grant belegen; einen
   fehlenden Eintrag bildet es nach. Jede andere eigene zieht es zurück und beendet es. Für fremde gilt „Nicht
   zugelassene Sitzung“.
3. Ein `authorize` aus der verlorenen Zeit kann noch wirken. PAM wartet `lateEffectBound` nach dem Restore, ohne diese
   Frist bis `PROCESS_ENDED` für Bindung und Klasse. Erst ein danach begonnenes `observe` mit `complete = true` schließt
   den Abgleich ab. Bleibt es unvollständig, ist das unbekannte Exposition; dann schließen ihn auch zwei nicht
   begünstigte Personen mit `EXPOSURE_END` für Bindung und Klasse ab, sobald kein Aufruf mehr wirken kann.
4. Eine Sitzung, die in der Sicherung läuft und inzwischen beendet ist, bleibt beendet.

**Stilllegung, Nachfolge und Aktualisierung:** Eine Sitzung ist offen, bis ihr Ende belegt ist. Für offene Zulassungen
und Sitzungen gelten die Regeln der LH-FA-18.b zu Vorgängen des Wegs `PAM`. Mit `BINDING_RETIRING` lässt PAM an der
Bindung nichts mehr zu. Vor einer Nachfolge ordnet danach eine berechtigte Person das Ende der Sitzungen an; PAM zeigt
ihr vorher die betroffenen Empfänger. `OBSERVE`, `WITHDRAW` und `TERMINATE` laufen nach einer Aktualisierung des
Adapters auch mit den jetzt freigegebenen Nachweisen (`SPEC-006`).

**Aufzeichnungen ansehen:** PAM speichert nur die Referenz. Sie anzuzeigen verlangt eine eigene Berechtigung, und PAM
auditiert jede Anzeige. Ob jemand die Aufzeichnung selbst öffnen, ausführen oder löschen darf, entscheidet das System,
in dem sie liegt (LH-FA-16).

**Personen:** Jede Handlung verlangt eine eigene Berechtigung. „Begünstigt“ gilt wie unter „Fehlen im Ziel feststellen“
(LH-FA-18.a); für nicht lesbare Zuordnungen gilt „Zuordnung nicht lesbar“, das Freigeben einer Sitzungsregel kann Zugang
ermöglichen.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Sitzungsregel freigeben | zwei verschiedene | dürfen vorlegen, nicht freigeben; ebenso auslösende Personen einer Notfallregel dafür |
| Sitzungsregel zurückziehen | eine | zulässig |
| Sitzung anfordern | der Empfänger selbst, Person oder Workload | – |
| Zulassung zurückziehen oder Sitzung beenden, auch alle vor einer Nachfolge oder Aktualisierung | eine | zulässig |
| Aufzeichnungsreferenz anzeigen | eine | ausgeschlossen, ebenso der Empfänger dieser Sitzung auch nach dem Ende seines Grants, bei einem Workload jede ihm bei der Zulassung oder jetzt zugeordnete Person |
| `PROCESS_ENDED` oder `EXPOSURE_END` feststellen | zwei verschiedene | ausgeschlossen |

**Audit:** PAM hält Empfänger, Grant, Zweck, Ressource, Zielkonto, Operationen, Zulassung, Beginn und Ende der Sitzung,
jeden Ausfall der Aufzeichnung und jede Abweisung fest, nie Sitzungsinhalte. Lässt sich das Ereignis nicht dauerhaft
sichern, lässt PAM nichts zu (LH-FA-16). In einem Notfall genügt der Ersatznachweis (LH-FA-09.a).

### LH-FA-09.a — Notfallzugriff

Das Verfahren, mit dem eine vorab bestimmte Person ohne Genehmigung im Einzelfall einen befristeten Zugang erhält. Ein
**Notfallweg** ist eine freigegebene Notfallregel (`SPEC-077`) mit genau einem Zugang: einer Herausgabe (LH-FA-06.a),
einer vermittelten Sitzung (LH-FA-08.a) oder einem Recht, das PAM über die BLF bereitstellt. Eine **Auslösung** ist eine
einzelne Nutzung (`SPEC-078`). Das **Notfallziel** ist das Konto, die Rolle oder die Ressource, zu der der Weg führt,
bei einer Sitzung deren Zielkonto. Mehrere Wege können dasselbe Ziel haben, etwa mit verschiedenem Umfang.

**Grundsätze:**

- **Es entfällt allein die Genehmigung im Einzelfall.** An ihre Stelle tritt die Notfallregel. Jede andere Prüfung
  bleibt: Mandant, Ziel, Umfang, Anmeldung, Nachweise, Bedingungen, Betriebsgrenzen und Freigabesperren.
- **Kein Weg außerhalb der Regel.** Was keine Notfallregel nennt, lehnt PAM ab. Einen allgemeinen Notfallzugang gibt es
  nicht.
- **Kein Notfall ohne Nachweis.** Lässt sich die Auslösung weder im Audit noch im Ersatznachweis dauerhaft festhalten,
  beginnt sie nicht.
- **Nach jeder Nutzung wird aufgeräumt.** Bis das bestätigt ist, ist der Weg nicht wieder bereit.

**Notfallregel:** Freigeben verlangt zwei verschiedene Personen: Eine legt vor, eine andere gibt frei. Die freigebende
ist weder in der vorgelegten Fassung noch in einer geltenden Notfallregel für dasselbe Notfallziel als auslösende Person
genannt, auch nicht in der bisherigen Fassung derselben Regel, und an der Ressource nicht begünstigt („Fehlen im Ziel
feststellen“, LH-FA-18.a); sonst ist das `FOUR_EYES_VIOLATION`. Prüfung und Freigabe sind je Notfallziel eine unteilbare
Einheit, auch gegenüber den Regeln unter „Andere Regeln“; von zwei gleichzeitigen Freigaben sieht die zweite die erste.
Beide Personen sehen, wovon der Weg abhängt und welche anderen Regeln für denselben Zugang gelten. Zurückziehen darf
eine Person allein, denn es beendet nur neue Auslösungen; PAM meldet es sofort allen, die die Regel als zu
benachrichtigen nennt. Solange an einem Notfallziel eine Auslösung offen ist, gibt PAM für dieses Ziel keine
Notfallregel frei, außer bei einer gemeldeten externen Nutzung. Die auslösende Person darf bis zur Prüfung der Auslösung
für das Ziel keine vorlegen oder freigeben. Ruht eine Notfallregel oder eine Regel oder Abbildung, die der Weg braucht,
nach einer Überprüfung, gilt LH-FA-15.a, „Ruhen“.

Freigeben setzt voraus, dass der Zugang selbst möglich ist: Die Herausgabe-, Sitzungs- und Wechselregel, die er braucht,
gilt, oder das bereitzustellende Recht ist nach LH-FA-18.a freigebbar. Entfällt das später, meldet und eskaliert PAM es
(`EMERGENCY_TEST_FAILED`).

**Andere Regeln:** Wen eine geltende Notfallregel als auslösende Person nennt, gibt für dasselbe Notfallziel keine
Herausgabe-, Sitzungs- oder Wechselregel frei; vorlegen darf die Person sie. Am Zurückziehen einer Wechselregel wirkt
sie nicht mit, auch nicht als vorlegende. Dasselbe gilt, solange eine Auslösung der Person an diesem Ziel nicht geprüft
ist, auch wenn die Regel zurückgezogen ist oder eine neue Fassung die Person nicht mehr nennt. Eine Sitzungsregel ist
betroffen, wenn das Notfallziel zu ihren Zielkonten gehört. Erfasst eine Regel mehrere Konten, Rollen oder eine ganze
Klasse, genügt ein betroffenes Ziel. Hat eine auslösende Person eine solche Regel schon früher freigegeben, zeigt PAM
das beim Freigeben der Notfallregel an.

**Abhängigkeiten:** Die Regel nennt jedes System, ohne das der Weg nicht funktioniert, etwa Anmeldung,
Credential-Dienst, Vermittler, BLF oder Ziel, und was bei dessen Ausfall gilt. Ein Weg, dessen Recht die BLF erst
bereitstellt (`PROVISIONED`), ist bei deren Ausfall und bei Ausfall des Audits nicht nutzbar, denn die BLF schreibt ihr
Audit in derselben Transaktion wie jeden Übergang eines Auftrags (`open-iam:SPEC-679` Nr. 2). PAM lehnt ihn dann vor dem
Festhalten ab. Fällt das Audit während der Nutzung aus, wartet auch der Entzug über die BLF und ist eskalierte
Exposition. PAM zeigt das beim Freigeben an. Ist PAM selbst ausgefallen, gibt es über PAM keinen Zugang. Die Regel kann
dafür auf einen Weg außerhalb von PAM verweisen; diesen setzt PAM nicht durch.

**Externe Nutzung:** Meldet eine Person die Nutzung eines Wegs außerhalb von PAM, hält PAM die meldende Person fest,
benachrichtigt alle in der Regel genannten Empfänger, behandelt das genannte Konto wie bei einem Verdacht (`COMPROMISE`,
LH-FA-07.a) und verlangt die Prüfung wie bei einer Auslösung. Auf die Bereitschaft wirkt die Meldung nur, wenn das Konto
das Notfallziel ist. Der Wechsel allein räumt sie nicht auf, denn Sitzungen und Token, die dabei entstanden sind, können
ihn überleben: `CLEARED` ist sie erst, wenn das Konto gewechselt ist und zwei verschiedene, nicht begünstigte Personen
auch deren Ende feststellen (`EXPOSURE_END`, `SPEC-039`). Diese Feststellung entfällt nur, wenn die Notfallregel für
diesen Weg nachweist, dass nichts überlebt (`externalPath`, `SPEC-077`). Kann PAM nichts wechseln, etwa weil kein Konto
genannt ist, tritt die Feststellung, die auch das Ende dieses Zugangs umfasst, an die Stelle des Wechsels und ist immer
nötig. Wer den Weg genutzt hat, darf keine der beiden Personen sein (`FOUR_EYES_VIOLATION`); wer die Nutzung nur
gemeldet hat, darf es. Ist die nutzende Person nicht bekannt, erklärt jede der beiden ausdrücklich, es nicht gewesen zu
sein. Bis dahin ist die Nutzung eskalierte Exposition und das Notfallziel, wenn es das Konto ist, nicht `FREE`.

**Auslösen:**

1. **Anfordern.** Die Person löst für sich selbst aus, mit eigener `requestId`, Notfallweg und Begründung. Für eine
   andere Person oder einen Workload löst niemand aus. Eine schon bekannte `requestId` liefert nur den Stand.
2. **Prüfen.** Schlägt eine Prüfung fehl, entsteht kein Zugang, und PAM hält die Abweisung fest:
   - Die Regel gilt, nennt die Person, und keine Sperre schließt sie aus, auch keine Zugangssperre für sie oder für den
     Notfallweg (`ACCESS_BLOCKED`, LH-FA-10.a); Mandant und Anmeldung stimmen mit ihr überein (`EMERGENCY_DENIED`).
   - Die Anmeldung erfüllt die in der Regel verlangte Stärke und Aktualität. Ein Notfall senkt sie nicht; soll bei
     Ausfall eines Anmeldeverfahrens ein anderes genügen, nennt die Regel es vorab.
   - Der Weg ist bereit („Bereitschaft“; `EMERGENCY_PATH_NOT_READY`).
   - Die Voraussetzungen des Zugangs nach LH-FA-06.a, Schritt 2 und 3, oder LH-FA-08.a, Schritt 2, sind erfüllt, soweit
     PAM sie ohne den Grant prüfen kann. Sonst nennt PAM deren Code.
   - Die Bindung ist nutzbar wie für einen genehmigten Grant (LH-FA-18.a, Schritt 7).
3. **Festhalten.** PAM hält die Auslösung, den Notfall-Grant und das Audit-Ereignis in einer unteilbaren Einheit fest;
   das Notfallziel ist damit `IN_USE`. Zwei gleichzeitige Auslösungen am selben Ziel sind so ausgeschlossen. Der Grant
   erfasst höchstens Ressource und Operationen der Regel und endet spätestens nach `maxDuration`. Statt einer
   Genehmigung nennt er Regel und Fassung.
4. **Benachrichtigen.** PAM benachrichtigt sofort alle in der Regel genannten Empfänger (`SPEC-085`) mit Person, Weg,
   Grund und Ende. Scheitert das, wiederholt PAM es und eskaliert; der Zugang bleibt bestehen.
5. **Zugang.** Er entsteht nach LH-FA-06.a, LH-FA-08.a oder über die BLF, mit jeder dort verlangten Regel und Prüfung.
   Bei Fristen und Anmeldung gilt der engere Wert aus Notfallregel und jener Regel. Kennt etwa ein anderer das Passwort
   eines Kontos mit `EXCLUSIVE`, scheitert die Herausgabe auch im Notfall. PAM weist beim Freigeben der Notfallregel
   darauf hin, wenn andere Regeln dasselbe Konto erfassen; ein eigenes Notfallkonto vermeidet das.

**Keine Verlängerung:** Ein Notfall-Grant wird nie verlängert. Wer länger Zugang braucht, beantragt einen genehmigten
Grant oder nutzt einen anderen Notfallweg, dessen Regel die Person nennt.

**Ersatznachweis:** Er tritt ein, wenn das Audit das Ereignis nicht dauerhaft annimmt. Er liegt in einer geschützten
Ablage des Betreibers (`SPEC-079`), die die Regel vorab nennt. Ausstehende Nachweise oder eine offene Lücke hindern eine
Auslösung nicht (LH-FA-16.a, „Notfall“).

- PAM schreibt den Nachweis, bevor der Grant gilt, und hält seinen eigenen Stand danach ohne Audit-Ereignis fest.
  Bestätigt die Ablage ihn nicht dauerhaft, beginnt der Notfall nicht (`EMERGENCY_EVIDENCE_LOST`). Entsteht danach kein
  Grant, schreibt PAM auch das dorthin.
- Solange das Audit ausfällt, gehen alle Ereignisse dieser Auslösung in die Ablage, auch die der Herausgabe oder
  Sitzung. Nur für sie genügt dort der Ersatznachweis. Nimmt die Ablage ein späteres Ereignis nicht an, beendet PAM den
  Notfall und eskaliert.
- Ist das Audit wieder verfügbar, überträgt PAM die Einträge, vergleicht Anzahl und Reihenfolge und eskaliert jede
  Lücke. Bis dahin ist die Prüfung der Auslösung nicht abschließbar.
- Beim Start und beim Übertragen liest PAM die Ablage auch nach Einträgen ohne eigene Auslösung, etwa nach einem
  Absturz. PAM hält die `useId` zuerst dauerhaft als `FAILED` fest. Danach kann kein anderer Prozess dafür noch einen
  Grant festhalten; hat einer es inzwischen getan, gilt dessen Auslösung. Erst dann überträgt PAM den Eintrag als
  gescheiterten Versuch. Nach einem Restore gilt stattdessen „Restore“.
- Was außer dem Audit ausfällt, ersetzt die Ablage nicht. Kann PAM seinen eigenen Stand nicht festhalten, beginnt
  nichts.

**Beenden:** Der Notfall endet mit `maxDuration`, wenn die auslösende Person ihn beendet, wenn eine berechtigte Person
das anordnet, die Person ihre Berechtigung verliert oder das Konto, dem PAM ein Recht gab, nicht mehr allein ihr gehört
(LH-FA-05.a). Das Zurückziehen der Regel beendet ihn nicht. PAM entzieht den Zugang wie bei jedem Grant (LH-FA-10).

**Aufräumen:** Mit dem Ende ist das Notfallziel `RESTORING`. Es wird erst `FREE` und die Auslösung `CLEARED`, wenn alles
davon belegt ist:

- Jede Sitzung aus der Auslösung ist beendet, jede Lease widerrufen und jedes bereitgestellte Recht entzogen, soweit
  kein anderer gültiger Bedarf es verlangt. Braucht ein anderer Grant oder ein Grundbedarf dasselbe Recht, genügt der
  Beleg, dass der Bedarf aus der Auslösung entfallen ist (LH-FA-11).
- Hat PAM ein verwaltetes Credential herausgegeben, ist es gewechselt und das alte nachweislich ungültig. Der Wechsel
  wartet nicht auf andere Grants; `maxGrantWait` gilt hier nicht. Nach einer Sitzung wechselt PAM es, wenn die Regel das
  mit `rotateAfterSession` verlangt. Entstand nachweislich kein Zugang, entfällt der Wechsel.
- Es besteht keine verbleibende oder unbekannte Exposition aus der Auslösung. Ein offenes Ende einer Voraussetzung
  außerhalb von PAM zählt nicht; PAM zeigt es an (LH-FA-19.a, „Ende“).

Bis dahin meldet PAM die Exposition und dass das Ziel nicht bereit ist und eskaliert spätestens nach `maxRevocationTime`
(`SPEC-018`). Die nachträgliche Prüfung hält die Bereitschaft nicht auf.

**Bereitschaft:** Stand und Sperren hängen am Notfallziel (`SPEC-086`), nicht an einer Regel; eine andere Regel, Fassung
oder Art des Zugangs umgeht sie nicht. Ein Weg ist bereit, wenn sein Ziel `FREE` ist und seine geltende Fassung einmal
eine Prüfung bestanden hat, die begann, nachdem das Ziel zuletzt `FREE` wurde (`freeSince`). PAM beginnt diese Prüfung
von selbst und wiederholt sie bis zum Bestehen mindestens einmal je `maxEnvironmentAge` (`SPEC-018`). Testeintrag und
Testnachricht wiederholt es dabei nur, soweit sie noch nicht gelungen sind. Eine vorgelegte Fassung prüft es einmal vor
der Freigabe, danach nur auf Verlangen, und zeigt das Ergebnis; besteht sie, zählt das für die Bereitschaft.

**Regelmäßige Prüfung des Wegs:** PAM prüft jeden Weg mindestens einmal je `testInterval`, ohne einen Zugang
herzustellen: Bindung und Nachweise, die Voraussetzungen des Zugangs wie beim Auslösen, `check` des Credentials,
vollständiges `observe` des Vermittlers, Annahme eines Testeintrags durch den Ersatznachweis und Zustellung einer
Testnachricht. Schlägt sie fehl oder ist sie überfällig, meldet und eskaliert PAM das (`EMERGENCY_TEST_FAILED`).
Auslösen bleibt nach einer früher bestandenen möglich, denn dabei prüft PAM ohnehin alles neu. Eine Übung mit Zugang ist
eine gewöhnliche Auslösung mit `drill`, mit allen Folgen.

**Nachträgliche Prüfung:** Jede Auslösung außer einer mit `FAILED` prüft eine Person mit eigener Berechtigung, die weder
ausgelöst noch eine externe Nutzung selbst gemeldet hat und weder in der Regel als auslösende Person genannt noch
begünstigt ist; sonst ist das `FOUR_EYES_VIOLATION`. Wer die Notfallregel vorgelegt oder freigegeben hat, darf prüfen.
Sie sieht Begründung, Umfang, Ablauf, Nachweise mit Lücken und das Ergebnis des Aufräumens und entscheidet mit
Begründung:

- `JUSTIFIED`: Die Auslösung ist abgeschlossen.
- `NOT_JUSTIFIED`: PAM eskaliert und sperrt die Person am Notfallziel für alle Wege. Über einen Weg darf sie erst wieder
  auslösen, wenn zwei Personen eine nach der Entscheidung vorgelegte Fassung freigegeben haben, die sie nennt. Wer
  freigibt, sieht die Sperre. Eine vorher vorgelegte Fassung hebt sie nicht auf.

Bleibt die Entscheidung länger als `reviewWithin` nach dem Ende aus, eskaliert PAM (`EMERGENCY_REVIEW_OVERDUE`). Eine
ausbleibende Entscheidung gilt nie als `JUSTIFIED`.

**Ausfall und Neustart:** Jeder Prozess der Installation führt eine offene Auslösung nach ihrem festgehaltenen Stand
weiter, auch Benachrichtigung, Entzug und Aufräumen. Ob ein Zugang ohne PAM endet, richtet sich nach den Nachweisen
seines Wegs (`ABSOLUTE_EXPIRY`).

**Restore:** Für jeden wiederhergestellten Mandanten (LH-FA-18.a, „Restore“) ist zunächst kein Notfallweg bereit. PAM
gleicht jedes Notfallziel ab:

1. **Regeln und Sperren.** Hier öffnet die Regel allein den Zugang. Deshalb belegen äußere Nachweise, dass die Regel in
   dieser Fassung noch gilt und wen Sperren am Ziel ausschließen. Fehlt der Beleg, ist sie erst nach einer neuen
   Freigabe durch zwei Personen nutzbar; PAM zeigt ihnen, dass Sperren fehlen können.
2. **Auslösungen.** PAM bildet solche der verlorenen Zeit aus dem Audit außerhalb des Restore-Bereichs und dem
   Ersatznachweis nach und schließt sie wie oben ab, auch mit der nachträglichen Prüfung.
3. **Bereitschaft.** Belegen die Nachweise lückenlos, dass das Ziel nicht genutzt wurde, ist es `FREE`. Sonst gilt es
   als genutzt, und PAM räumt auf, auch mit dem Wechsel eines verwalteten Credentials. In beiden Fällen setzt der
   Abschluss des Abgleichs `freeSince` neu, und danach folgt die Prüfung des Wegs.

**Personen:** Jede Handlung verlangt eine eigene Berechtigung. Für nicht lesbare Zuordnungen gilt „Zuordnung nicht
lesbar“ (LH-FA-18.a); das Freigeben einer Notfallregel kann Zugang ermöglichen.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Notfallregel freigeben | zwei verschiedene | dürfen vorlegen, nicht freigeben; ebenso die auslösenden Personen der vorgelegten Fassung und jeder geltenden Notfallregel für dasselbe Ziel, auch der bisherigen Fassung |
| Notfallregel zurückziehen | eine | zulässig |
| Notfall auslösen | eine in der Regel genannte, für sich selbst | – |
| Notfall vorzeitig beenden | eine | zulässig |
| Nutzung eines Wegs außerhalb von PAM melden | eine | zulässig |
| Ende nach externer Nutzung feststellen | zwei verschiedene | ausgeschlossen, ebenso die nutzende Person; die nur meldende ist zulässig |
| Auslösung nachträglich prüfen | eine | ausgeschlossen, ebenso die auslösende, jede in der Regel genannte auslösende und bei externer Nutzung die meldende Person |

**Audit:** PAM hält Regel und Fassung, Person, Begründung, Umfang, Beginn und Ende, Benachrichtigungen, Aufräumen,
Prüfungen des Wegs, die nachträgliche Entscheidung und jede Abweisung fest, nie ein Credential.

### LH-FA-10.a — Entzug und verbleibende Exposition

Wie PAM einen Zugang beendet und wann das als belegt gilt. Ein **Entzug** (`SPEC-102`) gehört zu genau einem Grant und
besteht aus einzelnen **Maßnahmen**. **Verbleibende Exposition** ist jeder Zugang, dessen Ende verlangt, aber nicht
belegt ist; ob er besteht, kann dabei unbekannt sein.

**Grundsätze:**

- **Nur Belege zählen.** Die Erfolgsmeldung eines Adapters genügt nicht. Ein Zugang ist entzogen, wenn sein Fehlen
  nachgelesen ist oder zwei Personen es feststellen (LH-FA-18.a, „Fehlen im Ziel feststellen“).
- **Eine Sperre ist kein Entzug.** Sie verhindert Neues; Bestehendes bleibt Exposition, bis sein Ende belegt ist.
- **Ein Entzug wird nicht aufgeschoben.** Niemand kann ihn anhalten, um Arbeit abzuschließen; dafür ist ein neuer Grant
  nötig.
- **Aus Exposition entsteht kein Recht.** PAM gibt nichts frei, weil ein Zugang ohnehin noch besteht.

**Anlässe:** jedes Ende eines Grants (`endReason`, `SPEC-090`), eine Zugangssperre (unten) und ein Grund aus der
Entzugsvorgabe. Ende oder Grund und der Beginn des Entzugs stehen in derselben Transaktion.

**Entzugsvorgabe:** Die Abbildung legt vorab fest (`SPEC-088`), was über das Ende des Grants hinaus gilt. Wer sie
freigibt und wer den Antrag genehmigt, sieht sie:

- **Bedingung nicht mehr durchgesetzt** oder Vorgabe durch das Profil eingeschränkt (`GRANT_CONDITION_NOT_ENFORCED`,
  `CAPABILITY_RESTRICTED`, bei `RIGHTS_BOUNDED` auch `EFFECTIVE_RIGHTS_EXCESSIVE` und nach Ablauf von `maxInventoryAge`
  `EFFECTIVE_RIGHTS_UNPROVEN`; `onConditionLost`): Der Grant endet, oder der Zugang bleibt mit sofortiger Eskalation.
- **Voraussetzung außerhalb von PAM weggefallen** (`onLost`): LH-FA-19.a, „Wegfall“. Auch bei `WITHDRAW` gelten die
  Maßnahmen 1 bis 4 samt Belegen und Fristen.
- **Freigabesperre der Bindung** (`onHold`): Der Zugang bleibt bis zum Ende des Grants, oder der Grant endet, sobald die
  Sperre länger als `holdTolerance` besteht. Für einen begonnenen Grant bestimmt allein die Entzugsvorgabe, was in
  diesen beiden Fällen geschieht, nicht die Neubewertung (LH-FA-02.a).
- **Überlebendes** (`survivors`): Je Teil nennt sie, was dessen Ende überleben kann, etwa Sitzungen, die mit einem
  herausgegebenen Passwort geöffnet wurden, abgeleitete Token, Delegationen oder in einer Sitzung Gestartetes, und wie
  es endet: PAM beendet es über eine genannte Bindung, es läuft nach einer nachgewiesenen Höchstdauer ab, oder es ist
  nicht beendbar. Dass nichts überlebt, verlangt einen Nachweis; ohne ihn gilt `UNKNOWN`. Bei `RELEASE` und `SESSION`
  zählt das nur, wenn etwas herausgegeben oder zugelassen wurde.

Nutzt ein Grant mehrere Abbildungen, gilt das Strengste: Enden vor Bleiben, die kürzeste Frist. Ein Notfall-Grant ohne
Abbildung bleibt bei einer weggefallenen Bedingung oder einer Freigabesperre bis zu seinem Ende bestehen, und PAM
eskaliert sofort; Überlebendes nennt bei ihm die Notfallregel (`SPEC-077`). Wer sie freigibt, sieht das auch, weil ein
Notfallweg erst wieder bereit ist, wenn nichts Überlebendes mehr offen ist (LH-FA-09.a, „Aufräumen“).

**Maßnahmen,** soweit der Grant sie braucht. PAM beginnt jede, sobald ihre Voraussetzung erfüllt ist; scheitert eine,
laufen die anderen weiter:

1. **Neues verhindern:** keine Herausgabe, keine Zulassung; offene Zulassungen zurückziehen (LH-FA-08.a).
2. **Rechte entziehen** (LH-FA-11.a) und **Leases widerrufen** (LH-FA-06.a).
3. **Sitzungen beenden** (LH-FA-08.a) und Überlebendes beenden oder ablaufen lassen. Eine Höchstdauer zählt ab dem
   belegten Ende des Rechts.
4. **Bekannte Credentials wechseln** (LH-FA-07.a, `GRANT_END`). Wartet der Wechsel auf andere Grants, bleibt der alte
   Wert so lange Exposition.
5. **Voraussetzungen abmelden** (LH-FA-19.a, „Ende“).

Nicht nötige Maßnahmen weist PAM mit Grund aus, etwa weil kein Wert herausgegeben wurde oder ein anderer gültiger Bedarf
dasselbe Recht verlangt. Im zweiten Fall zeigt PAM, durch welchen Grant der Empfänger weiter Zugang hat.

**Stand eines Entzugs:**

| Stand | Bedeutung |
|---|---|
| `REQUESTED` | verlangt, noch keine Maßnahme bestätigt |
| `PARTIAL` | mindestens eine bestätigt, mindestens eine offen |
| `UNKNOWN` | der Ausgang mindestens einer Maßnahme ist ungeklärt, oder es kann Unbekanntes überlebt haben; geht `PARTIAL` vor |
| `REVOKED` | jede geforderte Maßnahme ist bestätigt oder das Fehlen festgestellt, und nichts Überlebendes ist offen |

`REVOKED` ist kein Ende für immer: Beobachtet PAM den Zugang wieder, ohne ihn neu bereitgestellt zu haben, ist der
Entzug wieder offen.

**Fristen und Eskalation:** Jeder Entzug ist nach `maxRevocationTime` überfällig (`REVOCATION_INCOMPLETE`), und PAM
eskaliert spätestens `maxEscalationTime` danach (`SPEC-018`). Kennt PAM vorher ein Hindernis, eskaliert es sofort und
nennt Zugang, Empfänger, Ursache und zulässige Schritte. Solange Exposition besteht, wiederholt es die Eskalation je
`maxEscalationTime`. Wer sie entgegennimmt, wird festgehalten; das beendet sie nicht. PAM versucht jede Maßnahme weiter,
bis sie bestätigt ist, soweit ihr Abschnitt das erlaubt; Aufträge der BLF nach LH-FA-18.a, „Wiederaufnahme von
Entzügen“.

**Nicht beendbar:** Kann etwas überleben, das niemand beenden oder ablaufen sehen kann, bleibt der Entzug `UNKNOWN`, bis
zwei nicht begünstigte Personen das Ende feststellen (`EXPOSURE_END`, `SPEC-039`). Wer die Abbildung freigibt und den
Antrag genehmigt, sieht das vorher.

**Zugangssperre:** Bei einem Sicherheitsereignis sperrt eine berechtigte Person oder die Anwendung unter ihrer
technischen Identität einen Empfänger oder eine Ressource (`SPEC-103`), mit Begründung. Die Sperre wirkt sofort. Die
Sperre einer Ressource betrifft jeden Grant und Antrag, der sie selbst oder in einem Teil seiner Abbildung nennt, und
jeden Notfall, dessen Ziel sie ist.

- Jeder betroffene Grant endet, jeder offene Antrag wird `STALE`, und neue nimmt PAM nicht an (`ACCESS_BLOCKED`).
  Herausgegebene Credentials gelten als verdächtig (`COMPROMISE`, LH-FA-07.a).
- Die Sperre einer Person umfasst jeden Grant, der sie begünstigt, außer den eines Workloads; diese zeigt PAM an, damit
  sie einzeln gesperrt werden können.
- Die gesperrte Person handelt in PAM nicht mehr: Sie genehmigt nichts, gibt nichts frei, stellt nichts fest und löst
  keinen Notfall aus. Auch in ihrer Vertretung handelt niemand (`representedPersonId`). Was sie genehmigt oder
  freigegeben hat, bleibt gültig, soweit es schon gewirkt hat; PAM zeigt es an. Was zur Wirkung noch eine weitere Person
  braucht, etwa die erste von zwei Genehmigungen, eine vorgelegte Fassung oder eine erste Feststellung, zählt nicht mehr
  und ist neu zu beginnen.
- Die Sperre einer Ressource beendet auch laufende Notfälle, lässt neue aber zu, denn dafür kann der Notfallweg gerade
  nötig sein. Wer sperrt, kann ihn ausdrücklich mit sperren.
- Aufheben verlangt zwei verschiedene Personen. Ausgeschlossen ist, wer selbst gesperrt oder begünstigt ist, wessen
  Grant durch die Sperre endete und wer einem gesperrten Workload oder dem Workload eines so beendeten Grants jetzt
  zugeordnet ist oder es beim Sperren war (`SPEC-103`). Ist eine dieser Zuordnungen beim Aufheben nicht lesbar, nimmt
  PAM es nicht an (`WORKLOAD_ASSIGNMENT_UNREADABLE`). War sie es beim Sperren nicht oder fehlen diese Angaben nach einem
  Restore, erklären beide Personen ausdrücklich, dass keiner ihrer Grants durch die Sperre endete und sie damals nicht
  zugeordnet waren. Wer gesperrt hat, darf eine davon sein. Kein beendeter Grant lebt dadurch wieder auf.
- PAM meldet jede Sperre sofort über die Anwendung, auch den Personen, die sie aufheben dürfen, soweit es sie kennt.
  Bleiben davon weniger als zwei übrig, zeigt es das vorher an; die Sperre wirkt trotzdem, und die Anwendung vergibt die
  Berechtigung an andere.
- Bei ausgefallenem Audit lässt sich eine Sperre setzen, aber nicht aufheben.

**Nachfolge einer Bindung:** Zugangssperren, offene Entzüge und die Bindungen in `survivors` gehen im Übergang auf die
neuen Ressourcen über (LH-FA-18.b). Sperren an beiden Seiten bestehen nebeneinander. Bei einem Neuaufbau geht nichts
über; PAM zeigt beim Vorlegen und Freigeben der neuen Bindung jede bestehende Zugangssperre an Ressourcen anderer
Bindungen mit demselben `targetSystemId` oder Endpunkt, auch stillgelegter, damit eine berechtigte Person sie dort neu
setzt.

**Ende während einer Rücknahme** (LH-FA-04.a): Der Entzug übernimmt deren offene Maßnahmen mit ihrer bisherigen Frist
und, was schon belegt ist, als `CONFIRMED`. Nach einem neuen Versuch zählt kein Beleg von davor: Was PAM seither
bereitgestellt oder herausgegeben hat, bekommt eine eigene Maßnahme (`withdrawal`, `SPEC-101`).

**Neustart und Restore:** PAM setzt offene Entzüge vor jeder erweiternden Arbeit fort. Fristen laufen ab dem
ursprünglichen Beginn. Nach einem Restore gehören Zugangssperren und Entzüge zum Abgleich (LH-FA-18.a, „Restore“).

**Personen:** Jede Handlung verlangt eine eigene Berechtigung. Für nicht lesbare Zuordnungen gilt „Zuordnung nicht
lesbar“ (LH-FA-18.a).

| Handlung | Personen | Begünstigte |
|---|---|---|
| Entzugsvorgabe freigeben | zwei verschiedene, mit der Abbildung | wie dort |
| Entzug auslösen (Widerruf) | eine (LH-FA-03.a) | zulässig |
| Hängenden Entzug erneut anstoßen | eine | zulässig |
| Ende feststellen | zwei verschiedene | ausgeschlossen |
| Zugangssperre setzen | eine oder die Anwendung | zulässig |
| Zugangssperre aufheben | zwei verschiedene | ausgeschlossen, ebenso die gesperrte Person, Empfänger der durch die Sperre beendeten Grants und die Personen hinter einem gesperrten oder so betroffenen Workload |

**Audit:** PAM hält Anlass, jede Maßnahme mit Ergebnis und Beleg, jede nicht nötige mit Grund, jeden Wechsel des Stands,
jede Eskalation und jede Zugangssperre fest. Fällt das Audit aus, läuft ein Entzug weiter, soweit sein Weg das erlaubt,
und PAM eskaliert die Lücke (LH-FA-16).

### LH-FA-11.a — Sollzustand aus mehreren Bedarfen

Wie PAM aus allen gültigen Grants ableitet, was im Ziel bestehen soll. Ein **Bedarf** ist, was ein Teil `PROVISIONED`
eines Grants an einer Ressource verlangt; dazu kommt der Grundbedarf (LH-FA-18.a, „Letzter Bedarf“).

- **Ableiten:** Der Sollzustand einer Ressource ist die Vereinigung aller Bedarfe von Grants in `ACTIVE`. Ist deren
  Bereitstellung `WITHDRAWING` oder `WITHDRAWN` (`SPEC-101`), zählt nur, was keinen Zugang gibt, etwa Begrenzungen. PAM
  leitet ihn bei jeder Änderung vollständig neu ab, nie aus dem Istzustand. Gleiche Grants ergeben immer dasselbe.
- **Gemeinsames Recht:** Verlangen mehrere Grants dasselbe Recht, besteht es, bis der letzte endet. Endet einer, ist
  sein Entzug insoweit belegt, wenn der Bedarf nachweislich entfallen ist (`OTHER_DEMAND`).
- **Gemeinsame Rolle:** Sie darf niemandem mehr geben, als sein Grant erfasst (LH-FA-02.a, „Abbildung“). Das gilt auch
  für Rechte, die erst durch mehrere Grants zusammen entstehen, soweit die Abbildungen sie nennen (`combined`,
  `SPEC-088`). Hält eine zugesagte Begrenzung zusammen mit bestehenden Grants nicht, entsteht der neue nicht
  (`GRANT_CONDITION_NOT_ENFORCED`).
- **Unvereinbare Bedarfe:** Verlangen zwei Grants verschiedene Werte desselben Felds, entsteht der neue nicht
  (`DEMAND_CONFLICT`); der bestehende bleibt unverändert. Verglichen wird mit jedem Grant in `SCHEDULED` oder `ACTIVE`,
  dessen Fenster sich überschneidet, in derselben unteilbaren Einheit wie das Entstehen. Beim Beginn wiederholt PAM das;
  besteht dann ein Konflikt, wartet der Grant, und PAM eskaliert. Eine Person löst das, indem sie einen Grant beendet
  oder eine andere Abbildung freigeben lässt. PAM wählt keinen Wert aus.
- **Verschiedene Enden:** Kennt das Ziel nur ein Ende für die ganze Ressource, gilt das späteste, wenn keiner der Grants
  `ABSOLUTE_EXPIRY` verlangt. Verlangt es einer, ist ein abweichendes Ende ein unvereinbarer Bedarf, außer zwischen
  einem Grant und seiner Verlängerung: Dort gilt ab deren Beginn das neue Ende.
- **Vorrang:** Allein eine Zugangssperre und eine von der BLF geführte Schutzmaßnahme übersteuern Bedarfe, und nur im
  festgehaltenen Umfang. Wer sie auslöst, sieht vorher, welche anderen Grants betroffen sind.
- **Mehrere Bindungen:** PAM führt den Stand je Teil. Scheitert einer, gilt „Unvollständig“ (LH-FA-04.a).

### LH-FA-12.a — Wege der Ausführung

Welcher Vorgang über die BLF-Provisionierung läuft und welcher über einen Vertrag von PAM. Der Weg steht je Fähigkeit
fest (`SPEC-003`); weder Adapter noch Betreiber wählen ihn.

| Vorgang | Weg | Geregelt in |
|---|---|---|
| Rollen, Mitgliedschaften, Konten und Ressourcen anlegen, ändern, entziehen | `BLF` | LH-FA-04.a, LH-FA-10.a, LH-FA-11.a |
| Vorhandene Ressource übernehmen, Bestand der verwalteten abgleichen | `BLF` | LH-FA-14.a, LH-FA-18.a |
| Vorhandenes Credential herausgeben | `PAM`, ohne Änderung im Ziel | LH-FA-06.a |
| Dynamisches Credential ausgeben und widerrufen | `PAM` | LH-FA-06.a |
| Credential wechseln | `PAM` | LH-FA-07.a |
| Sitzung zulassen, beobachten, beenden | `PAM` | LH-FA-08.a |
| Umgebung, Vorschau, Rechte und Konten lesen | `PAM`, nur lesend | LH-FA-05.a, LH-FA-14.a, LH-FA-18.a |

**Weg `BLF`:** PAM leitet den Sollzustand ab und zeichnet ihn in derselben Transaktion auf wie die fachliche Änderung;
die Ausnahme bei ausgefallenem Audit nennt LH-FA-16.a, „Ausfall“. Auftrag, Wiederholung, Schreibsperre, Verifikation und
Eigentum liegen in der BLF (`open-iam:SPEC-675` bis `open-iam:SPEC-679`). Vor jedem Schreibaufruf fragt sie PAM, ob die
Freigabe noch gilt (`ReleaseCheck`, LH-FA-18.a). Als umgesetzt gilt nur, was nachgelesen ist.

**Weg `PAM`:** Für jeden Vorgang, der im Ziel wirkt, gilt:

1. **Festhalten vor dem Aufruf.** Eigene Kennung (`operationId`), Gegenstand, Grundlage und Frist stehen dauerhaft fest,
   bevor PAM den Adapter ruft.
2. **Prüfen unmittelbar vorher.** Grant oder Regel, Bindung, Sperren, Zeit und Grenzen des Ziels gelten noch; sonst
   beginnt der Aufruf nicht. Beendet oder begrenzt er Zugang nur, wozu auch ein schützender Wechsel zählt, verlangt er
   weder einen geltenden Grant noch eine Bindung ohne Freigabesperre; was er braucht, sagt der jeweilige Abschnitt. Das
   gilt vor jedem weiteren Aufruf desselben Vorgangs erneut.
3. **Höchstens ein Aufruf.** PAM wiederholt nur, wenn der Adapter sicher nichts gesendet hat oder der Vertrag dieselbe
   Kennung nachweislich nur einmal wirken lässt. Entzüge und Beenden sind so entworfen, dass eine Wiederholung nichts
   zusätzlich öffnet.
4. **Unbekannter Ausgang** ist weder Erfolg noch Fehler. Der Vorgang bleibt gesperrt, PAM klärt durch Lesen und führt,
   was bestehen kann, als Exposition. Ersatz gibt es nur, wo der Abschnitt ihn vorsieht und eine zulässige Person ihn
   anordnet.
5. **Verspätete Wirkung** erkennt PAM beim nächsten Lesen, meldet sie und entzieht sie, soweit das sicher möglich ist.

Ein Aufruf, der unterwegs ist, lässt sich nicht sicher abbrechen. Endet die Freigabe solange, beginnt kein weiterer,
außer er beendet oder begrenzt Zugang nur, und eine Wirkung gilt als Exposition.

**Mehrere Wege in einem Grant:** Jeder Teil läuft auf seinem Weg und wird für sich bestätigt; bereit ist der Grant erst
mit allen (LH-FA-04.a). Eine gemeinsame Transaktion über Ziele gibt es nicht.

**Grenze des Adapters:** Er übersetzt und beobachtet. Fehlt ihm etwas, um eine Vorgabe genau umzusetzen, lehnt er ab; er
schwächt nicht ab und wählt nicht zwischen Konflikten. Was die Verträge ihm nicht übergeben, darf er nicht voraussetzen.

### LH-FA-13.a — Zielbindung und Fremdbestand

Wo PAM an einem Ziel handeln darf. Die Einzelheiten stehen in den genannten Abschnitten; hier steht, wie sie
zusammenwirken. **Vor jedem Schreiben im Ziel** müssen alle Prüfungen bestehen, und keine ersetzt eine andere.
Ausgenommen ist, was Zugang nur beendet oder begrenzt, einschließlich eines schützenden Wechsels: Es läuft auch unter
einer Freigabesperre und nach dem Ende des Grants, soweit der jeweilige Abschnitt es erlaubt (LH-FA-07.a, LH-FA-10.a,
LH-FA-18.a); Bereich, Eigentum und Kennung gelten dafür, wie sie dort geregelt sind.

| Prüfung | Frage | Geregelt in |
|---|---|---|
| Bindung | Ist sie freigegeben, ohne Sperre, und gehört sie zum Mandanten? | LH-FA-18.a, `SPEC-006` |
| Bereich | Liegt die Ressource darin, und ist er gegen jede andere Bindung abgegrenzt? | LH-FA-18.a, `BINDING_OVERLAP` |
| Eigentum | Hat PAM die Ressource angelegt oder ausdrücklich übernommen? | LH-FA-18.a, „Übernahme einer vorhandenen Ressource“ |
| Kennung | Ist es noch dieselbe Ressource? | LH-FA-01.a |
| Umfang | Sind Feld, Mitglied und Operation freigegeben? | LH-FA-18.a, `SPEC-006` |
| Fähigkeit | Ist sie für Klasse, Operation und jetzige Umgebung nachgewiesen? | LH-FA-18.a, Schritt 6 und 7 |

Eigentum prüft PAM nur, wo ein dauerhafter Sollzustand entsteht. Für den Wechsel eines Credentials tritt die Aufnahme
des Kontos an seine Stelle (LH-FA-07.a), für Sitzung und Herausgabe die freigegebene Regel.

- **Fremdbestand** meldet PAM und lässt ihn unverändert (LH-FA-14.a). Weder Registrierung (LH-FA-01.a) noch eine
  Vorgabe, die ihn nennt, noch ein hingenommener Befund ändert daran etwas.
- **Überschneidung:** Zwei Bindungen im selben Bereich sind nur mit nachgewiesener Koordination zulässig. Andere
  Installationen sieht die BLF nicht; den Beleg, dass dort niemand unkoordiniert denselben Bereich beschreibt, prüft der
  Betreiber (`coordinationRef`, `SPEC-006`), und wer die Bindung freigibt, sieht das. Lässt sich ein Bereich nicht
  sicher abgrenzen, gibt PAM ihn nicht frei.
- **Nachweis entfällt:** Ändern sich Produktversion, Edition, Protokoll, Konfiguration oder Umfang oder läuft ein
  Nachweis ab, entstehen keine neuen Zugriffe. Für bestehende gilt die Entzugsvorgabe (LH-FA-10.a).
- **Technischer Zugang:** Die Rechte jedes Kontos, mit dem ein Adapter auf dem Weg `PAM` oder `BLF` arbeitet, reichen
  höchstens so weit wie Bereich und Umfang der Bindung. Reichen sie weiter oder kann PAM das nicht lesen, sehen es beide
  Personen beim Freigeben, je Weg getrennt (`adapterAccount`, `SPEC-034`). Eine spätere Abweichung meldet und eskaliert
  PAM; sie sperrt nichts.

### LH-FA-14.a — Bestandsaufnahme und Befunde

Wie PAM erfasst, was im Ziel an privilegierten Konten, Rechten, Leases und Sitzungen besteht, und wie es Abweichungen
einordnet. Was bei Abweichungen einer verwalteten Ressource gilt, sagt LH-FA-18.a, „Abweichungen“.

**Quellen:** Ein **Bestandslauf** einer Bindung fasst zusammen, was ihre Verträge liefern:

| Quelle | Liefert |
|---|---|
| Bestandslauf der BLF (`open-iam:SPEC-679` Nr. 1) | Abweichungen der verwalteten Ressourcen; eigene Objekte, die die BLF nicht mehr führt. Fremde Objekte zählt sie an Bindungen von PAM nur (`withheld`) |
| Rechteabfrage `LIST` (`SPEC-123`) | privilegierte Konten und effektive Rechte im Bereich der Bindung, auch fremde |
| `find` (`SPEC-056`), `observe` (`SPEC-068`), `check` und Speicher (LH-FA-07.a) | Leases, Sitzungen und Stand der Credentials, nie einen Wert |

**Umfang:** Er ist der Bereich der freigegebenen Bindung. Wer eine Bindung freigibt, sieht je Klasse, welche Quelle
fehlt und was dadurch unbeobachtet bleibt. Eine Bindung ohne Rechteabfrage ist zulässig; ihre Rechte gelten dann als
nicht beobachtbar.

**Wann:** PAM beginnt einen Lauf nach der Freigabe einer Bindung, nach jeder Entscheidung über eine Abweichung, auf
Anordnung einer berechtigten Person und so oft, dass der letzte vollständige nie älter als `maxInventoryAge`
(`SPEC-018`) ist. Gelingt das nicht, meldet und eskaliert PAM es (`INVENTORY_OVERDUE`). Neue Grants mit `RIGHTS_BOUNDED`
entstehen an dieser Bindung dann nicht; andere bleiben zulässig, und wer genehmigt, sieht das Alter des Bestands.

**Vollständigkeit:** Ein Lauf ist nur vollständig, wenn jede für die Klasse vorhandene Quelle bis zum Ende gelesen hat
und das bestätigt. Belegt der Nachweis der BLF für eine Klasse keinen vollständigen Bestand, gilt diese Quelle dort als
nicht vorhanden; was sie zeigt, zählt trotzdem.

- Aus einem unvollständigen folgt nie, dass etwas fehlt, gelöscht oder sicher ist. Was er zeigt, zählt trotzdem.
- Ein offener Befund endet nur, wenn ein späterer Lauf dieselbe Stelle vollständig gelesen hat und ihn nicht mehr zeigt,
  mit der Bindung oder, bei `EXPIRED`, wenn „Fehlen im Ziel feststellen“ (LH-FA-18.a) erfüllt ist.
- PAM zeigt zu jeder Bindung, wann zuletzt vollständig gelesen wurde und was außerhalb des Lesbaren liegt.

**Einordnen:** Jedes gelesene Recht vergleicht PAM mit gültigen Grants, Grundbedarf und offenen Entzügen. Ein Befund
(`SPEC-124`) hat genau eine Art:

| Art | Bedeutung | Folge |
|---|---|---|
| `MISSING` | ein bereitgestelltes Recht fehlt | Der Grant ist nicht bereit. PAM stellt nichts von selbst wieder her (LH-FA-18.a, „Abweichungen“) |
| `EXPIRED` | das Recht stammt aus einem beendeten Grant oder einer eigenen Bereitstellung, zu der keine Bindung von PAM noch einen Bedarf führt | verbleibende Exposition; PAM entzieht (LH-FA-10.a). Führt die BLF das Objekt nicht mehr, entfernt es der Betreiber im Ziel, und es gilt „Fehlen im Ziel feststellen“ (LH-FA-18.a) |
| `EXCESSIVE` | ein Empfänger mit gültigem Grant darf mehr als dieser erlaubt | Meldung und Eskalation; Entziehen nur, was PAM selbst bereitgestellt hat oder worüber LH-FA-18.a, „Abweichungen“ entscheiden lässt |
| `FOREIGN` | ein privilegiertes Recht oder Konto, das PAM weder bereitgestellt noch übernommen hat | Meldung; PAM ändert nichts |
| `UNOBSERVABLE` | PAM kann die Stelle nicht oder nicht sicher lesen | Meldung; sie gilt nie als frei von Rechten |

Treffen mehrere zu, gilt die erste in der Reihenfolge `EXPIRED`, `EXCESSIVE`, `MISSING`, `FOREIGN`, `UNOBSERVABLE`. Eine
fehlende Lease oder Sitzung löst nie eine neue Ausgabe oder Zulassung aus.

- **Eigenes Objekt einer anderen Bindung:** PAM vergleicht zuerst mit den Ressourcen aller seiner Bindungen. Gehört das
  Objekt zu einer, ist es kein Befund.
- **Herausgegebene und vermittelte Konten:** Kein fremdes Recht ist, was eine geltende Abbildung oder Notfallregel an
  einem Konto oder einer Rolle ihrer Teile `RELEASE` oder `SESSION` in `conveys` nennt, auch wenn gerade kein Grant
  gilt. Was darüber hinausgeht, ist an diesen Konten und Rollen immer `FOREIGN`, auch während ein Grant gilt. Die
  Prüfung eines Grants mit `RIGHTS_BOUNDED` bleibt davon unberührt.
- **Verwaltete Ressource:** Beruht ein Recht auf einem Mitglied oder Wert, den ein `DriftRecord` (`SPEC-030`) schon
  nennt, ist es kein eigener Befund. Darüber entscheidet eine Person nach LH-FA-18.a, „Abweichungen“; hinnehmen lässt es
  sich nicht.
- **Nicht beobachtbar:** Einen Befund `UNOBSERVABLE`, den die Personen beim Freigeben der Bindung sahen, zeigt PAM nur
  an. Ein später entstandener wird eskaliert, bis die Stelle wieder lesbar ist oder eine Freigabe ihn nennt.

**Entscheiden:** Über einen Befund `EXCESSIVE` oder `FOREIGN` entscheidet eine berechtigte, nicht begünstigte Person:

- **Bereinigen lassen:** Der Betreiber entfernt das Recht im Ziel. Der Befund endet mit dem nächsten vollständigen
  Lesen.
- **Unter Verwaltung nehmen:** Das geschieht allein durch eine Übernahme (LH-FA-18.a).
- **Hinnehmen** mit Begründung und Ende, höchstens `maxAcceptance` (`SPEC-018`). PAM eskaliert den Befund bis dahin
  nicht weiter. Er bleibt sichtbar, und die Bedingung `RIGHTS_BOUNDED` erfüllt er nicht. Ändert sich Recht, Stelle,
  Inhaber oder Weg, ist es ein neuer Befund. Ändert sich die Art oder wem das Konto zugeordnet ist, endet die Hinnahme.

Ohne Entscheidung bleibt ein solcher Befund offen, und PAM eskaliert ihn (LH-FA-16.a).

**Ansehen:** Konten, Rechte und Befunde zeigt PAM allein Personen mit einer eigenen Berechtigung dafür, dem Empfänger
nur, was seinen eigenen Zugang betrifft. Wer einen Antrag genehmigt, eine Bindung freigibt, einen Grant überprüft oder
über den Befund entscheidet, sieht dafür, was diesen Vorgang betrifft.

**Personen:** „Begünstigt“ gilt wie unter „Fehlen im Ziel feststellen“ (LH-FA-18.a); begünstigt ist auch, wem das Konto
des Befunds zugeordnet ist (`SPEC-122`), bei einem Workload jede ihm zugeordnete Person (`SPEC-063`). Ist es keinem
einzelnen Subjekt zugeordnet, ist eine dieser Zuordnungen nicht lesbar oder ist der Inhaber eine Rolle oder Gruppe,
erklärt die hinnehmende Person ausdrücklich, das Recht weder zu nutzen noch dadurch begünstigt zu sein. PAM hält das
fest und zeigt es bei jeder späteren Eskalation des Befunds.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Bestandslauf anordnen | eine | zulässig |
| Befund hinnehmen | eine | ausgeschlossen |
| Hinnahme vorzeitig beenden | eine | zulässig |
| Bestand und Befunde ansehen | eine, mit eigener Berechtigung | zulässig |

**Stilllegung und Nachfolge:** Mit `RETIRED` enden die Befunde der Bindung; beide Personen sehen die offenen vorher.
Eine Exposition bleibt bei ihrem Entzug. Ein Befund `EXPIRED` ohne eigenen Entzug bleibt als Exposition bestehen, bis
„Fehlen im Ziel feststellen“ (LH-FA-18.a) erfüllt ist. Eine Hinnahme geht nicht über; bei einer Nachfolge findet der
erste Lauf der neuen Bindung, was noch besteht.

**Aufbewahren:** Einen geschlossenen Befund und einen Lauf löscht PAM mit dem letzten Nachweis dazu (LH-FA-16.a). Der
letzte vollständige Lauf je Bindung bleibt.

**Neustart und Restore:** Einen abgebrochenen Lauf beginnt PAM von vorn. Nach einem Restore zählt kein früherer Lauf und
keine Hinnahme; PAM beginnt neu, sobald die Zugänge zugeordnet sind (LH-FA-18.a, „Restore“).

**Audit:** PAM hält jeden Lauf mit Umfang, Vollständigkeit und Zahl der Befunde je Art fest, jeden Befund mit seinem
Ende und jede Entscheidung mit Begründung.

**Grenzen:** PAM bemerkt eine Änderung im Ziel erst mit dem nächsten Lesen. Was außerhalb des freigegebenen Bereichs
oder des lesbaren Umfangs liegt, findet es nicht.

### LH-FA-15.a — Rezertifizierung

Wie PAM bestehende Berechtigungen und dauerhafte Freigaben regelmäßig von Personen überprüfen lässt. Ein
**Überprüfungsplan** (`SPEC-097`) legt fest, was wie oft von wem überprüft wird und was gilt, wenn niemand entscheidet.
Eine **Überprüfung** (`SPEC-098`) ist der einzelne Vorgang zu genau einem Objekt.

**Was überprüft wird:** Grants, Zugriffsvorgaben, Abbildungen, Herausgabe-, Sitzungs-, Wechsel- und Notfallregeln sowie
freigegebene Bindungen samt ihren Ausnahmen (`unprovenOperations`, `unguardedClasses`, LH-FA-18.a, Schritt 6).
Notfall-Grants gehören nicht dazu; für sie gilt die nachträgliche Prüfung (LH-FA-09.a).

**Grundsätze:**

- **Schweigen ist keine Bestätigung.** Bleibt die Entscheidung aus, führt PAM die Folge aus, die der Plan nennt.
- **Bestätigen erweitert nichts.** Es verlängert keinen Grant, ändert keine Regel und hebt keine Sperre auf. Ein Grant
  endet weiter zu seinem Zeitpunkt.
- **Jedes Objekt wird einzeln entschieden.** Eine gemeinsame Bestätigung für mehrere nimmt PAM nicht an.
- **PAM setzt keine Frist ein.** Objekte ohne Plan laufen weiter; PAM weist sie berechtigten Personen aus,
  Notfallregeln, Vorgaben ohne Genehmigung und Bindungen mit Ausnahmen zuerst.

**Plan freigeben:** Eine Person legt vor, eine andere gibt frei. Die freigebende ist durch kein erfasstes Objekt
begünstigt und in keiner erfassten Notfallregel als auslösende Person genannt; sonst ist das `FOUR_EYES_VIOLATION`. Sie
sieht die erfassten Objekte, wie viele davon sofort fällig werden, die Folgen, die Notfallwege, die von einem erfassten
Objekt abhängen, und alle Objekte, für die keine zulässige prüfende Person übrig bleibt. Das stellt PAM nur für einzeln
genannte Personen fest; nennt der Plan eine Gruppe, zeigt es „nicht feststellbar“. Jede Änderung ist eine neue Fassung.
Eine offene Überprüfung behält dabei ihr `dueAt` oder bekommt ein früheres, frühestens das neue `decideWithin` nach der
Freigabe; dasselbe gilt, wenn ein weiterer Plan hinzukommt; prüfende Personen und Folgen richten sich nach der geltenden
Fassung. Erfasst diese das Objekt nicht mehr, ist die Überprüfung `CLOSED`; das sieht, wer freigibt. Auch das
Zurückziehen verlangt zwei Personen, denn danach überprüft niemand mehr.

Erfassen mehrere Pläne ein Objekt, gilt die kürzeste Frist, und die Folgen gelten zusammen. Prüfen darf nur, wen jeder
von ihnen zulässt; bleibt feststellbar niemand übrig, weist PAM die Freigabe ab.

**Schritte:**

1. **Fällig werden.** PAM eröffnet die Überprüfung nach Ablauf von `interval`, gerechnet ab der letzten Bestätigung oder
   Freigabe des Objekts, bei einem Grant ab der letzten Genehmigung durch eine Person. Bei einem Grant ohne Genehmigung
   zählt die letzte Bestätigung eines Grants seiner Kette, sonst ihr Beginn (LH-FA-03.a). Ist ein Objekt beim Freigeben
   des Plans schon länger ungeprüft, eröffnet PAM sofort, und `decideWithin` beginnt dann.
   - **Bindung:** Als Freigabe zählt nur eine der Art `APPROVAL` oder `CONFIGURATION`. PAM zeigt dabei beiden Personen
     die geltenden Ausnahmen immer vollständig, auch ohne Plan. Eine `CONFIRMATION` ändert weder die Frist noch eine
     Beanstandung und schließt keine Überprüfung ab.
2. **Zeigen.** Die prüfende Person sieht Umfang, Empfänger, Zweck, Begründung, wer genehmigt oder freigegeben hat,
   frühere Überprüfungen, offene Abweichungen und Verdachtsmeldungen, was sich seither geändert hat und wann das Objekt
   zuletzt genutzt wurde. Kann PAM die Nutzung nicht feststellen, steht das dabei; fehlende Nutzung ist nie eine
   Entscheidung.
3. **Entscheiden,** immer mit Begründung:
   - `CONFIRM`: Das Objekt bleibt unverändert, und die Frist beginnt neu.
   - `END`: Einen Grant widerruft PAM (LH-FA-03.a). Eine Vorgabe, Abbildung, Herausgabe-, Sitzungs- oder Notfallregel
     ruht sofort (unten), bis sie nach ihren eigenen Regeln zurückgezogen oder neu freigegeben ist. `endGrants` des
     Plans gilt dabei ebenso; die Person sieht vorher, welche Grants enden. Eine Wechselregel und eine Bindung gelten
     als beanstandet weiter, und PAM eskaliert je `decideWithin`, bis zwei Personen die Wechselregel zurückziehen
     (LH-FA-07.a), die Bindung stillgelegt oder das Objekt neu freigegeben ist. Eine Sperre der Bindung setzt nur, wer
     dazu berechtigt ist (LH-FA-18.a).
4. **Festhalten.** Entscheidung, Audit-Ereignis und Wirkung stehen in derselben unteilbaren Einheit. Lässt sich das
   Ereignis nicht dauerhaft sichern, nimmt PAM keine Bestätigung an. `END` wirkt trotzdem, und PAM eskaliert die Lücke
   (LH-FA-16).

Die Entscheidung bindet den Digest des Objekts. Hat es sich seit der Anzeige geändert, weist PAM sie ab (`REVIEW_STALE`)
und zeigt es neu. Eine neue, von zwei Personen freigegebene Fassung schließt die offene Überprüfung ab.

**Wer prüfen darf:** wen der Plan nennt, mit eigener Berechtigung und der verlangten Anmeldung; jeden anderen weist PAM
ab und hält das fest. Bestätigen darf nicht, wer durch das Objekt begünstigt ist, den Antrag gestellt hat oder in der
Notfallregel als auslösende Person genannt ist, auch nicht über eine Gruppe, einen zugeordneten Workload oder eine
genannte Vertretung (`FOUR_EYES_VIOLATION`). Außerdem gelten dieselben Ausschlüsse wie beim Freigeben des Objekts oder,
bei einem Grant, beim Genehmigen seines Antrags. Für „Gegenseitige Freigabe“ (LH-FA-02.a) zählt eine Bestätigung wie
eine Freigabe, auch wenn später jemand anderes freigibt oder bestätigt. Durch eine Vorgabe ist begünstigt, wer zu ihren
Empfängern gehört, durch eine Abbildung, wen LH-FA-02.a dafür vom Freigeben ausschließt. Durch eine Bindung ist niemand
begünstigt; sie bestätigt jede Person, die der Plan nennt, außer wer den zuletzt freigegebenen Antrag der Art `APPROVAL`
oder `CONFIGURATION` oder den Antrag gestellt hat, aus dem die geltenden Ausnahmen stammen. Eine `CONFIRMATION` zählt
dabei nicht. Ebenso bestätigt niemand eine Fassung, die er selbst vorgelegt hat. Wer das Objekt genehmigt oder
freigegeben hat, darf prüfen, außer der Plan schließt das mit `excludeApprovers` aus. `END` dürfen auch diese Personen
entscheiden, denn es schränkt nur ein. Ist eine nötige Mitgliedschaft nicht lesbar, nimmt PAM keine Bestätigung an
(`GROUP_MEMBERSHIP_UNREADABLE`), und `END` nur von einer Person, die der Plan einzeln nennt.

**Ausbleibende Entscheidung:** PAM erinnert vorher über die Anwendung und eskaliert, sobald feststellbar niemand mehr
zulässig prüfen kann. Die Frist läuft dabei weiter. Nach `decideWithin` ist die Überprüfung `LAPSED` (`REVIEW_OVERDUE`),
und PAM eskaliert und führt die Folge aus:

| Objekt | Zulässige Folge |
|---|---|
| Grant | endet, PAM entzieht den Zugang (LH-FA-10) |
| Zugriffsvorgabe, Abbildung | ruht; der Plan legt fest, ob ihre Grants enden oder bis zu ihrem Ende laufen |
| Herausgabe- und Sitzungsregel | ruht |
| Notfallregel | ruht oder gilt weiter und eskaliert, wie der Plan es festlegt |
| Wechselregel | gilt weiter und eskaliert, denn ohne sie bliebe ein bekannter Wert länger gültig |
| Bindung | gilt weiter und eskaliert, denn sonst fiele das ganze Zielsystem aus |

Gilt das Objekt weiter, ist es als überfällig ausgewiesen, und PAM eröffnet mit dem Ablauf sofort eine neue Überprüfung.
Läuft auch sie ab, eskaliert PAM erneut.

**Ruhen:** Ein ruhendes Objekt gilt nicht, wo in dieser Spezifikation etwas Neues eine geltende Vorgabe, Abbildung oder
Regel verlangt. Überall sonst gilt es weiter: für „trifft zu“, für Ausschlüsse von Personen, für die Eindeutigkeit, für
das Beobachten und Beenden von Sitzungen, für laufende Vorgänge und bei der Neubewertung. So tritt keine laxere Vorgabe
an seine Stelle, und kein Schutz fällt weg.

- **Vorgabe, Abbildung:** Kein Antrag wird angenommen oder genehmigt, kein Grant entsteht (`REVIEW_OVERDUE`); offene
  Anträge werden `STALE`. Bestehende Grants, auch in `SCHEDULED`, enden mit `endGrants`; sonst bleiben sie bis zu ihrem
  Ende voll nutzbar.
- **Herausgabe-, Sitzungsregel:** Keine neue Herausgabe oder Sitzung beginnt, auch nicht unter einem bestehenden Grant.
  Laufende bleiben: eine Übergabe ab dem Verbrauchen, eine Sitzung ab `authorize`, wie beim Zurückziehen.
- **Ausnahme für den Notfall:** Ruht eine Herausgabe- oder Sitzungsregel oder eine Abbildung, weil die Entscheidung
  ausblieb, bleibt sie für Auslösungen einer geltenden, nicht ruhenden Notfallregel und für die Prüfungen dieses Wegs
  nutzbar; PAM eskaliert jede Auslösung darüber. `endGrants` beendet dann keinen Notfall-Grant. Hat eine Person sie mit
  `END` beendet, gilt das nicht. PAM meldet den Weg dann sofort allen, die die Notfallregel in `notify` nennt, als nicht
  bereit (`EMERGENCY_PATH_NOT_READY`).
- **Notfallregel:** Niemand löst über sie aus. PAM meldet das Ruhen sofort allen, die sie in `notify` nennt, wie beim
  Zurückziehen.

Zurückgezogen ist das Objekt damit nicht. Für ein ruhendes oder beanstandetes Objekt eröffnet PAM keine weitere
Überprüfung. Ruht es, weil die Entscheidung ausblieb, darf eine prüfende Person `END` nachholen; die abgelaufene
Überprüfung wechselt von `LAPSED` zu `ENDED`, und die Ausnahme für den Notfall entfällt.

**Verspätete Entscheidung:** Sie macht die Folge nicht rückgängig. Ein beendeter Grant braucht einen neuen Antrag. Ein
ruhendes Objekt gilt erst wieder, wenn zwei Personen es wie eine neue Fassung freigegeben haben. Gilt es weiter, genügt
eine Bestätigung in der neu eröffneten Überprüfung. Wer ein ruhendes Objekt neu freigibt, sieht, wer es warum beendet
hat oder dass die Entscheidung ausblieb. Eine vor dem Ruhen vorgelegte Fassung zählt dafür nicht; sie ist neu
vorzulegen.

**Nachfolge einer Bindung:** Im Übergang (LH-FA-18.b) übersetzt PAM auch den Umfang der Pläne nach derselben Zuordnung
wie Vorgaben und Abbildungen. Offene Überprüfungen, Fristen und das Ruhen gehen auf das übersetzte Objekt über und
beginnen nicht neu. Nennt ein Plan die alte Bindung, tritt die neue an ihre Stelle; ihre Frist beginnt mit ihrer
Freigabe. Regeln, die PAM nicht übersetzt, erfasst der Plan ab ihrer Freigabe für die neue Bindung, außer er nennt die
alte Regel einzeln. PAM zeigt beim Vorlegen und Freigeben der Nachfolge jeden Planeintrag, der danach nichts mehr
erfasst, und jede ruhende oder beanstandete Regel der alten Bindung samt Grund.

**Ausfall und Neustart:** Fristen laufen nach dem festgehaltenen Stand weiter; ist die Zeit unklar, wartet PAM mit
abgelaufenen und nimmt keine Bestätigung an. Von einer Entscheidung und dem Ablauf gilt, was zuerst festgeschrieben ist.

**Störung:** Konnte PAM in den letzten `graceAfterOutage` vor dem Ablauf keine Bestätigung annehmen, endet die Frist
frühestens `graceAfterOutage` nach dem Ende des Hindernisses. Schweigen bleibt auch dann keine Bestätigung.

- Hindernisse sind ein Ausfall von PAM oder des Audits, auch solange danach Nachweise ausstehen oder eine Lücke offen
  ist (LH-FA-16.a), eine unklare Zeit und eine nicht lesbare Mitgliedschaft oder Zuordnung, wenn PAM deshalb eine
  Bestätigung dieses Objekts abgewiesen hat. Wegen Letzterem und wegen einer offenen Lücke endet die Frist spätestens
  `graceAfterOutage` nach dem ursprünglichen Ablauf, auch wenn das Hindernis fortbesteht.
- Fehlt nur eine zulässige Person, läuft die Frist ab.
- PAM eskaliert ab dem ursprünglichen Ablauf und hält Hindernis und neue Frist fest. `END` nimmt es während der ganzen
  Zeit an.

**Restore:** Bestätigungen nach der Sicherung fehlen im wiederhergestellten Stand. Belegt das
Wiederherstellungsprotokoll eine (LH-FA-17.a), gilt sie mit ihrer Frist. Eine andere abgelaufene Frist löst keine Folge
aus: PAM eröffnet die Überprüfung nach dem Abgleich neu, einmal mit `decideWithin`. Dass ein Objekt vor dem Restore
ruhte, gleichen die Personen nach LH-FA-18.a, „Restore“ ab. Ist nicht belegt, dass es nicht ruhte, zeigt PAM das bei der
neu eröffneten Überprüfung an.

**Personen:** Für nicht lesbare Zuordnungen gilt „Zuordnung nicht lesbar“ (LH-FA-18.a).

| Handlung | Personen | Begünstigte |
|---|---|---|
| Überprüfungsplan freigeben oder zurückziehen | zwei verschiedene | dürfen vorlegen, nicht freigeben |
| Bestätigen | eine, die der Plan nennt | ausgeschlossen, ebenso wer das Objekt nicht freigeben oder genehmigen dürfte |
| Beenden oder beanstanden | eine, die der Plan nennt | zulässig |
| Ruhendes Objekt wieder zulassen | zwei verschiedene | wie beim Freigeben des Objekts |

**Audit:** PAM hält jede Fassung eines Plans, jede Überprüfung mit gezeigtem Digest, Person, vertretener Person,
Entscheidung und Begründung, jede Erinnerung, jede ausgeführte Folge und jede Abweisung fest.

### LH-FA-16.a — Audit und Betriebssteuerung

Wie PAM festhält, was geschah, wer es sieht, was bei einer Lücke gilt und wie eine Störung eine Person erreicht. Was je
Vorgang festzuhalten ist, sagt der Absatz „Audit“ seines Abschnitts; hier steht, wie.

**Grundsätze:**

- **Kein Zugang ohne Nachweis.** Was einen Zugang ermöglicht, gilt erst, wenn sein Nachweis dauerhaft gesichert ist.
  Allein für einen Notfall genügt der Ersatznachweis (LH-FA-09.a).
- **Schutz wartet nicht auf den Nachweis.** Was nur beendet oder einschränkt, läuft auch bei ausgefallenem Audit, soweit
  sein Weg das erlaubt; der Nachweis folgt.
- **Nichts wird geändert.** Ein Nachweis wird nie überschrieben. Eine Berichtigung ist ein neuer, der den alten nennt.
- **Kein Geheimnis und kein Inhalt.** Kein Nachweis enthält ein Credential, eine `SecretRef`, einen Sitzungsinhalt oder
  eine Aufzeichnung.

**Nachweis und Ereignis:** Zu jedem Vorgang schreibt PAM einen eigenen Nachweis mit den Einzelheiten (`SPEC-108`) und
übergibt der BLF in derselben Transaktion ein Ereignis für die Audit-Kette des Mandanten (`open-iam:SPEC-446` Nr. 7 c)).
Das Ereignis trägt nur Kennungen und Codes; seine `recordId` bildet PAM aus dem Inhalt des Nachweises. Weil die Kette
der BLF gegen unbemerkte Änderung gesichert ist (`open-iam:SPEC-123`), fällt auch ein geänderter oder fehlender Nachweis
auf. Schreibt PAM in einer Transaktion, die die BLF führt, belegt zunächst nur ihr Ereignis mit derselben Korrelation
den Vorgang. PAM merkt den Nachweis in dieser Transaktion als noch nicht gesichert vor und schreibt danach in eigener
Transaktion einen weiteren mit eigenem Ereignis, der dessen `evidenceId` nennt. Das hält nichts Neues auf; gelingt es
nicht bis `evidenceCheckInterval`, eskaliert PAM.

**Abweisungen** hält PAM in einer eigenen Transaktion fest, bevor die Person den Code erfährt. Die erste steht für sich.
Weitere derselben Person mit demselben Code zählt PAM in einem dauerhaften Zähler und schreibt daraus spätestens nach
`maxEscalationTime`, auch nach einem Neustart, einen Nachweis mit Anzahl, erstem und letztem Zeitpunkt. In derselben
Transaktion endet der Zähler.

**Entscheidungskette:** Jeder Nachweis nennt die, aus denen er folgt. Zu einem beendeten Zugriff führen so ohne Lücke:
Vorgabe und Abbildung mit Fassung, Antrag, jede Genehmigung, Grant, Bereitstellung je Teil, Herausgaben und Sitzungen,
Anlass des Endes, jede Maßnahme des Entzugs mit Beleg und die verbleibende Exposition. Für Teile über die BLF nennt PAM
Ressource, Sollversion und Auftrag, damit deren Ereignisse dazu auffindbar sind (`open-iam:SPEC-679` Nr. 2).

**Ausfall:** Das Audit ist ausgefallen, wenn Nachweis und Ereignis nicht zusammen dauerhaft gespeichert werden.

1. **Schutz läuft.** Wirksam wird, was Zugang nur beendet oder einschränkt: Widerrufen, Beenden, Sperren, jeder Entzug,
   ein Credential-Wechsel mit schützendem Anlass, das Melden eines Verdachts oder einer externen Nutzung und das
   Zurückziehen, soweit es keinen Zugang ermöglichen kann, ebenso das Entgegennehmen einer Eskalation. PAM hält den
   Stand ohne Ereignis fest und merkt den fehlenden Nachweis in derselben Transaktion vor (`SPEC-109`).
2. **Alles andere bleibt aus** (`AUDIT_UNAVAILABLE`): was Zugang ermöglichen, verlängern oder erweitern kann, ebenso
   Anträge, Anzeigen, Ausgeben und Feststellen. Dazu zählen das Zurückziehen einer Wechselregel, eines Überprüfungsplans
   und einer Vorgabe, wenn dafür zwei Personen nötig sind (LH-FA-02.a), und das Abbrechen eines Credential-Wechsels. Ein
   genehmigter Grant in `SCHEDULED` beginnt nicht. Abweisungen zählt PAM nur; kann es auch das nicht, antwortet es mit
   `AUDIT_UNAVAILABLE`.
3. **Entzug über die BLF.** Sie schreibt ihr Audit in dieselbe Kette. Scheitert daran die Aufzeichnung des Sollzustands,
   hält PAM das Ende des Bedarfs ohne sie fest, gleich ob ein Grant endet oder eine Teilbereitstellung zurückgenommen
   wird, und merkt die Aufzeichnung dauerhaft vor (`PendingRecording`, `SPEC-109`), ebenso die einer neuen
   Schutzmaßnahme. Es holt sie nach, sobald das Audit wieder annimmt; vorher zeichnet es an derselben Ressource keine
   Erweiterung auf. Beim Aufbau nach dem Start nennt es jeden so vorgemerkten Bedarf als entfallen. Bis dahin ist der
   Zugang eskalierte Exposition; was PAM selbst beenden kann, beendet es sofort.
4. **Nachholen.** Sobald das Audit wieder annimmt, trägt PAM jeden vorgemerkten Nachweis in seiner Reihenfolge nach, mit
   dem Zeitpunkt des Vorgangs und dem des Nachtrags. Bis keiner mehr aussteht, gilt Nr. 2 im Mandanten weiter, und jeder
   weitere Nachweis reiht sich dahinter ein, außer dem einer Notfallauslösung, der sofort zu sichern ist. Einträge, die
   eine Lücke nennt, überspringt PAM; sie zählen dafür nicht als ausstehend, und Folgenachweise nennen statt ihrer die
   `gapId`. Zähler von Abweisungen halten das nicht auf.
5. **Lücke.** Kann PAM einen Nachweis nicht nachholen oder nicht sagen, ob einer fehlt, hält es Zeitraum, betroffene
   Vorgänge und Ursache als Lücke fest und eskaliert. Bis zwei Personen sie geschlossen haben („Personen“), bleibt aus,
   was Zugang ermöglichen, verlängern oder erweitern kann. Eine schon begonnene Bereitstellung läuft weiter, weil Grant
   und Beginn belegt sind, außer nach einem Restore; neue Grants, Herausgaben und Sitzungen warten. Alles andere ist
   zulässig, auch Anträge, Feststellungen und Vergleiche, denn das Audit nimmt es an. Das Schließen entfernt auch die
   Vormerkungen, die die Lücke nennt; sein eigener Nachweis tritt an ihre Stelle.

**Notfall:** Er ist auch möglich, solange nachgeholt wird oder eine Lücke offen ist, nach einem Restore aber erst, wenn
die Restore-Sperre frei ist (LH-FA-18.a) und der Weg wieder bereit (LH-FA-09.a). Bis dahin hilft nur ein Zugang
außerhalb von PAM; die Anwenderdokumentation nennt das. Nimmt das Audit sein Ereignis an, braucht er keinen
Ersatznachweis. Was in die Ersatzablage geht, merkt PAM nicht zusätzlich vor (LH-FA-09.a).

Kann PAM auch seinen eigenen Stand nicht festhalten, beginnt nichts, und auch ein Entzug kann warten. Dann endet nur,
was das Ziel oder der Vermittler selbst beendet (LH-FA-04.a, „Ablauf“). PAM meldet das der Anwendung als Störung, sobald
es dazu imstande ist.

**Prüfen:** Die Kette prüft die BLF; den Lauf richtet der Betreiber regelmäßig ein (`open-iam:SPEC-482`), und die
Anwendung übergibt PAM jedes Ergebnis (`SPEC-115`). PAM rechnet mindestens einmal je `evidenceCheckInterval`
(`SPEC-018`) und auf Verlangen in beide Richtungen nach: Zu jedem eigenen Ereignis besteht der unveränderte Nachweis,
und jeder Nachweis ist durch ein Ereignis gesichert. Ausgenommen sind vorgemerkte, nach Ablauf gelöschte und solche,
deren Ereignis die BLF nach ihrer Frist entfernt hat. Dafür gibt der Betreiber der technischen Identität von PAM
`audit.read`. Gelingt in dieser Zeit keine vollständige Prüfung oder bleibt so lange ein Ergebnis der BLF aus, bei dem
sie die Kette wirklich geprüft hat, eskaliert PAM.

**Ungültiger Nachweis:** Fehlt einer, weicht er ab oder meldet die BLF `MANIPULATION`, ist das `EVIDENCE_INVALID`. PAM
eskaliert sofort, zeigt den betroffenen Vorgang als nicht belegt und berichtigt nichts. Laufende Zugriffe und neue
Grants hält das, anders als eine Lücke, nicht auf; wer berechtigt ist, sperrt sie (LH-FA-10.a, „Zugangssperre“). Den
Befund schließen zwei Personen mit Begründung („Personen“); der Nachweis bleibt als ungültig gekennzeichnet. Findet eine
spätere Prüfung denselben Befund unverändert wieder, zeigt PAM ihn an, ohne ihn neu zu öffnen.

**Ansehen und Ausgeben:** Jede Sicht gilt nur für den eigenen Mandanten.

- **Ansehen** zeigt Nachweise ohne Begründungen und ohne Aufzeichnungsreferenzen. Für beide braucht es je eine weitere
  Berechtigung; ohne sie zeigt PAM auch den Prüfwert einer Begründung nicht. PAM hält jede Anzeige mit Person und
  Suchangaben fest, und eine Abweisung ebenso.
- **Ausgeben** (Export) verlangt eine eigene Berechtigung und eine Begründung. PAM hält Umfang und Prüfwert der Ausgabe
  fest. Aufzeichnungsreferenzen gibt es nie mit aus.
- **Aufzeichnungen** selbst liegen nicht in PAM. Zugriff, Ausgabe und Löschung muss das System, in dem sie liegen,
  getrennt autorisieren und auditieren; wer eine Sitzungsregel vorlegt, unter der aufgezeichnet wird, nennt dafür einen
  Beleg (`recordingProtection`, `SPEC-065`), und wer sie freigibt, sieht ihn.
- **Grenze:** Ereignisse der BLF liest eine Person mit deren Berechtigung `audit.read`; das hält die BLF nicht fest
  (`open-iam:SPEC-481` Nr. 6).

**Aufbewahren und Löschen:** Der Betreiber legt `evidenceRetention` fest (`SPEC-018`); PAM hält jeden Wert mit seinem
Beginn fest. Ohne Angabe gibt PAM nichts frei.

- Vor Ablauf löscht niemand einen Nachweis, auch nicht mit einer Berechtigung (`EVIDENCE_IMMUTABLE`). Danach löscht PAM
  ihn von selbst. Das Löschen ist ein eigener Nachweis, der jede gelöschte `evidenceId` nennt und bleibt, solange die
  Kette eines ihrer Ereignisse führt.
- Mit dem letzten Nachweis eines Vorgangs löscht PAM auch dessen Begründungen, Aufzeichnungsreferenzen und eigene
  Datensätze (LH-QA-09.a). Was davon noch für eine Prüfung zählt, etwa für die gemeinsame Höchstdauer (LH-FA-03.a),
  bleibt ohne beide.
- Länger bleibt, worauf ein nicht beendeter Grant, eine geltende Fassung, ein ruhendes oder beanstandetes Objekt, eine
  offene Exposition, eine Zugangssperre oder eine Sperre am Notfallziel, eine ungeprüfte Auslösung, ein offener Befund
  oder ein anderer offener Vorgang beruht, samt der Kette dorthin und den Nachweisen, die sie in `secures` nennen.
- Eine kürzere Frist gilt nur für Nachweise, die danach entstehen, eine längere für alle vorhandenen.
- Mitglieder und Werte eines Übernahmeantrags (`SPEC-037`) löscht PAM, sobald der Antrag beendet ist und keiner seiner
  Aufrufe mehr wirken kann. Im Nachweis steht nur ihr Prüfwert.
- **Löschen eines Mandanten:** Löscht der Betreiber den Mandanten, entfernt die BLF auch die Nachweise. Ab dem Sperren
  des Mandanten kann PAM dort nichts mehr beenden oder ausgeben; Zugänge beendet und Nachweise gibt der Betreiber
  deshalb vorher aus. Die Anwenderdokumentation nennt diese Pflicht.

**Eskalation:** Wo ein Abschnitt „eskaliert“ sagt, entsteht eine Meldung (`SPEC-110`) mit Anlass, betroffenem Zugang,
Ursache, Frist und zulässigen Schritten.

- PAM stellt sie den Empfängern der ersten Stufe zu, die der Betreiber je Mandant festlegt. Nimmt sie niemand in
  `acknowledgeWithin` entgegen oder scheitert die Zustellung, geht sie zusätzlich an die nächste Stufe, nach der letzten
  wieder an alle.
- **Entgegennehmen** darf jeder Empfänger, auch ein begünstigter. Es hält nur das Weitergeben an die nächste Stufe auf,
  nicht den Vorgang. Besteht der Anlass `maxEscalationTime` nach dem Entgegennehmen noch, beginnt die Meldung wieder mit
  der ersten Stufe.
- Sie endet allein, wenn ihr Anlass endet. Mehrere gleiche Anlässe desselben Gegenstands sind eine Meldung mit Anzahl.
- Ohne mindestens einen Empfänger, der eine Person ist oder eine besetzte Stelle nennt, entsteht im Mandanten kein neuer
  Grant, und PAM gibt keine Regel und keine Bindung frei (`ESCALATION_NOT_CONFIGURED`). Genehmigte Grants beginnen und
  laufen weiter, und ein Notfall bleibt möglich, weil seine Regel eigene Empfänger nennt.
- Meldungen gehen auch bei ausgefallenem Audit hinaus. Kann PAM keine zustellen, ist das selbst eine Störung, die es der
  Anwendung anzeigt.

**Betriebssteuerung:** PAM zeigt jeden Vorgang, der wartet, scheitert oder ungeklärt ist, mit Ursache, Dauer,
betroffenen Grants und den Schritten, die der Person erlaubt sind. Andere Schritte bietet es nicht an.

| Lage | Zulässige Schritte |
|---|---|
| Einschränkender Auftrag in `QUARANTINED` | PAM nimmt ihn selbst wieder auf; eine Person kann das früher anstoßen, verwerfen nur nach „Wiederaufnahme von Entzügen“ und „Fehlende Ressource nach einem Wechsel“ (LH-FA-18.a) |
| Erweiternder oder neutraler Auftrag in `QUARANTINED` | fortsetzen oder verwerfen durch eine berechtigte Person; fortsetzen nur, solange `ReleaseCheck` für ihn `RELEASED` ergibt (LH-FA-18.a) |
| Ausgang eines Aufrufs unbekannt | Ziel lesen; nie ungeprüft wiederholen |
| Entzug nicht belegt | erneut anstoßen, Ende feststellen (LH-FA-10.a) |
| Credential-Wechsel offen | nach LH-FA-07.a, auch „Aufgeben“ |
| Lücke oder `EVIDENCE_INVALID` | prüfen und schließen durch zwei Personen |

Für Aufträge einer offenen Übernahme gilt allein LH-FA-18.a, „Übernahme einer vorhandenen Ressource“, Nr. 5. Fortsetzen
darf auch dort keine Person, die durch den Auftrag begünstigt wird; Verwerfen darf sie. Jeder Schritt verlangt eine
eigene Berechtigung, eine Begründung und einen Nachweis.

**Personen:** „Begünstigt“ gilt wie unter „Fehlen im Ziel feststellen“ (LH-FA-18.a).

| Handlung | Personen | Begünstigte |
|---|---|---|
| Betriebssicht ansehen (`SPEC-143`) | eine, eigene Berechtigung | zulässig |
| Nachweise ansehen | eine | zulässig |
| Begründungen ansehen | eine, eigene Berechtigung | zulässig |
| Nachweise ausgeben | eine, eigene Berechtigung | zulässig |
| Aufzeichnungsreferenz anzeigen | eine (LH-FA-08.a) | ausgeschlossen |
| Eskalation entgegennehmen | eine | zulässig |
| Erweiternden oder neutralen Auftrag fortsetzen | eine | ausgeschlossen |
| Lücke oder ungültigen Nachweis schließen | zwei verschiedene | ausgeschlossen, ebenso jede im Vorgang handelnde Person |
| Lücke nach einem Restore schließen | zwei verschiedene | zulässig, mit Angabe eigener Handlungen und Vorteile |
| Nachweis vor Ablauf löschen | niemand | – |

Kennt PAM bei einem ungültigen Nachweis oder einer anderen Lücke als der nach einem Restore die Beteiligten nicht,
erklärt jede der beiden schließenden Personen ausdrücklich, weder begünstigt zu sein noch gehandelt zu haben.

**Restore:** Nachweise, Vormerkungen, Lücken, Befunde und Meldungen seit der Sicherung fehlen. PAM hält diese Zeit in
jedem wiederhergestellten Mandanten je `restoreId` als eine Lücke fest und eskaliert offene Anlässe neu. War zugleich
das Wiederherstellungsprotokoll zurückgesetzt oder verändert (LH-FA-17.a), nennt die Lücke auch das; wer sie schließt,
sieht und bestätigt es.

- Der Abgleich nach LH-FA-18.a, „Restore“, läuft trotz der Lücke. Die Restore-Sperre gibt PAM erst frei, wenn sie
  geschlossen ist.
- Diese Lücke schließen zwei verschiedene berechtigte Personen nach dem Abgleich. Sie dürfen in dieser Zeit gehandelt
  haben oder begünstigt sein, denn sonst könnte es oft niemand. Jede gibt eigene Handlungen und Vorteile an, soweit sie
  sie kennt; PAM zeigt sie der anderen Person und hält sie im Nachweis fest.

**Grenzen:** Ereignisse seit dem letzten Prüfpunkt der Kette sind gegen jemanden mit Schreibzugriff auf die Datenbank
nicht gesichert (`open-iam:SPEC-123`). Ob eine Begründung vertrauliche Angaben enthält, kann PAM nicht prüfen; die
Eingabe weist darauf hin.

### LH-FA-17.a — Neustart und Restore

Wie PAM nach einem Neustart weiterarbeitet und woran es nach einem Restore erkennt, was noch gilt. Was je Gegenstand
abzugleichen ist, sagt der Absatz „Restore“ seines Abschnitts, den Ablauf insgesamt LH-FA-18.a, „Restore“. Hier stehen
die Nachweise dafür.

**Grundsätze:**

- **Der eigene Stand genügt nur nach einem Neustart.** Nach einem Restore kann er veraltet sein; dann zählt allein, was
  Nachweise außerhalb des Restore-Bereichs belegen.
- **Unbelegt heißt beendet, verbraucht oder gesperrt.** Weder der wiederhergestellte Stand noch das Ziel belegt, dass
  ein Zugang noch erlaubt ist.
- **Kein Zugang lebt auf.** PAM stellt nach einem Restore keinen Zugang von selbst wieder her. Sperren bildet es dagegen
  aus dem Protokoll nach. Wer den Zugang braucht, beantragt ihn neu.
- **Entzüge zuerst.** Nach jedem Start laufen einschränkende Arbeiten vor jeder erweiternden.

**Wiederherstellungsprotokoll:** Die äußeren Nachweise liegen in einem eigenen Protokoll (`SPEC-116`), das die Anwendung
anbindet. Es wird nicht zusammen mit der Datenhaltung gesichert oder zurückgesetzt, nimmt Einträge nur an und schützt
sie gegen fremdes Lesen und unbemerkte Änderung. Es enthält kein Credential, keine `SecretRef` und keine Begründung, nur
Kennungen, Fassungen, Zustände, Zeitpunkte und Prüfwerte.

PAM schreibt einen Eintrag für jede Änderung, die ein Abgleich später braucht:

| Gegenstand | Eingetragen wird |
|---|---|
| Grant | Beginn der Geltung mit Empfänger, Zeitfenster, Prüfwert und jedem Teil (Bindung, Klasse, Ressource, Konto oder Rolle); Übergang bei einer Nachfolge (LH-FA-18.b) mit neuem Prüfwert und den neuen Teilen; jedes vorzeitige Ende |
| Vorgabe, Abbildung, Herausgabe-, Sitzungs-, Wechsel- und Notfallregel, Überprüfungsplan | jede freigegebene Fassung mit Prüfwert, auch eine bei einer Nachfolge übersetzte; Zurückziehen; Ruhen und neue Zulassung |
| Überprüfung | Bestätigung mit neuer Frist |
| Übergabe und Zulassung | Verbrauch mit Empfänger, Generation oder Lease; belegtes Ende |
| Credential | geltende Generation, Verdacht, `unknownHolders` |
| Sperren | Setzen und Aufheben jeder Zugangssperre, Freigabesperre und Sperre an einem Notfallziel, mit Person oder Ressource und Umfang; bei einer Zugangssperre auch, wer sie deshalb nicht aufheben darf (`SPEC-103`) |
| Notfall | Auslösung, Ende, Aufräumen, Ergebnis der Prüfung |
| Adapterinstanz | Sperren und Aufheben; jeder Wechsel von Konfiguration oder Zugangsdaten mit Fassung |
| Bindung | jede Freigabe und Bestätigung mit Prüfwert über Stand und Bereich, gleich auf welchem Weg; dazu, was LH-FA-18.a, „Erst vergleichen, dann Zugänge zuordnen“ verlangt; Stilllegung, auch mit Rest; Übernahme und aufgegebene Zuordnung |
| Feststellungen | jede nach `SPEC-039` und `SPEC-041` |
| Lücke, ungültiger Nachweis (LH-FA-16.a) | Feststellen und Schließen |

**Schreiben:**

1. PAM merkt jeden Eintrag in der Transaktion der Änderung vor (`SPEC-117`) und überträgt ihn danach. Eine Änderung
   wartet nicht auf die Übertragung. Nur eine Übergabe oder Zulassung beginnt ihren ersten Aufruf erst, wenn der
   Verbrauch vorgemerkt ist. Fehlt später ein öffnender Eintrag, endet der Zugang; das ist sicher.
2. Fehlt dagegen ein schließender Eintrag, etwa ein Widerruf, könnte ein beendeter Zugang als belegt gelten. Deshalb
   schreibt PAM regelmäßig eine **Marke**: Bis zu diesem Zeitpunkt ist alles übertragen.
3. Liegt die letzte Marke länger als `maxRecoveryLogDelay` (`SPEC-018`) zurück, entsteht im Mandanten nichts Neues, bis
   alles übertragen ist (`RECOVERY_LOG_UNAVAILABLE`). Schutzmaßnahmen und Notfälle bleiben möglich, und PAM eskaliert.
   **Nichts Neues** heißt hier wie bei einer Lücke (LH-FA-16.a, „Ausfall“, Nr. 5): Neue Grants, Herausgaben, Sitzungen
   und Freigaben warten, eine begonnene Bereitstellung läuft weiter.
4. Ohne angebundenes Protokoll gibt PAM keine Regel und keine Bindung frei, und es entsteht kein Grant.
5. **Schlussmarke:** Vor einem geordneten Ende lässt der Betreiber PAM abschließen. Kein Prozess nimmt dann noch eine
   Änderung an; PAM überträgt alles und schreibt zuletzt die Schlussmarke. Der Abschluss gilt für alle Prozesse, auch
   neu gestartete, bis der Betreiber ihn beendet oder einen Restore angibt. Beendet er ihn, schreibt PAM zuerst eine
   gewöhnliche Marke und lässt erst dann Neues zu; Notfälle warten darauf nicht. Nach einem Restore steht an ihrer
   Stelle der Beginn des neuen Abschnitts. Entzüge und Schutzmaßnahmen laufen auch während des Abschlusses; PAM
   überträgt sie und schreibt danach eine neue Schlussmarke. Erklären darf der Betreiber den Abschluss
   (`RecoveryDeclaration`) nur, wenn danach jeder Prozess geordnet geendet und der letzte dabei gemeldet hat, dass seit
   der letzten Schlussmarke nichts lief. Fällt vorher ein Prozess oder die Datenhaltung aus, gilt das als Absturz.

**Neustart:** Jeder Prozess hält sich an diese Reihenfolge; keiner setzt voraus, dass die anderen beendet sind.

1. Offene Entzüge, Rücknahmen, Schutzmaßnahmen und das Beenden von Sitzungen fortsetzen. Darauf wartet nichts, auch wenn
   das Protokoll nicht lesbar ist.
2. Eigenen Stand und Protokoll vergleichen (unten). Bis der Vergleich ohne Befund ist, beginnt nichts Neues außer
   Notfällen, auch keine schon genehmigte Erweiterung: Die BLF hält sie seit der Initialisierung mit der Ursache
   `RECOVERY_CHECK_PENDING` an (LH-FA-18.a, `InitializationHoldCheck`). Ist das Protokoll nicht lesbar, wiederholt PAM
   den Vergleich und eskaliert. Notfälle sind bis dahin nur über Wege möglich, deren Recht nicht erst die BLF
   bereitstellt; andere sind nicht bereit (`EMERGENCY_PATH_NOT_READY`).
3. Vorgänge mit ungeklärtem Ausgang nach ihrem Abschnitt klären. PAM wiederholt keinen Aufruf, der gewirkt haben kann.
4. Ausstehende Nachweise und Einträge nachholen (LH-FA-16.a).
5. Übrige fällige Fristen ausführen und erst danach Erweiterungen fortsetzen, jede nach erneuter Prüfung.

**Restore erkennen:** Der Betreiber gibt jeden Restore an (`RestoreNotice`). Zusätzlich vergleicht PAM bei jedem Start
und danach mindestens einmal je `maxRecoveryLogDelay`:

- **Reihenfolge:** PAM liest zuerst, was der eigene Stand als übertragen führt, dann das Protokoll und zuletzt alle
  vergebenen Nummern des eigenen Stands. Eine Abweichung zählt erst, wenn ein danach begonnener zweiter Vergleich sie
  bestätigt; bis dahin beginnt nichts Neues, auch kein Notfall.
- **Restore nicht angegeben** (`RESTORE_UNDECLARED`): Das Protokoll kennt einen Eintrag, den der eigene Stand nicht
  vergeben hat. PAM setzt das als Freigabesperre an jeder Bindung des Mandanten und eskaliert, bis der Betreiber den
  Restore angibt. Es beginnt nichts Neues, auch keinen Notfall. Von den offenen Vorgängen laufen allein Entzüge,
  Schutzmaßnahmen und das Beenden von Sitzungen. `change`, `promote`, `invalidate`, `destroy`, `issue` und `authorize`
  ruhen, ebenso jede begonnene Bereitstellung, und keine Frist beendet oder vernichtet eine Generation. Einträge merkt
  PAM weiter vor und überträgt sie erst im neuen Abschnitt.
- **Protokoll zurückgesetzt oder verändert** (`RECOVERY_LOG_INVALID`): Ihm fehlt, was der eigene Stand als übertragen
  führt, oder ein Prüfwert passt nicht. Der eigene Stand gilt weiter, denn er ist nicht zurückgesetzt. Nichts Neues
  entsteht, bis zwei Personen das bestätigt haben und der neue Abschnitt vollständig ist. Notfälle bleiben möglich, seit
  einem Start mit derselben Grenze wie in Nr. 2 von „Neustart“. Danach vergleicht PAM ältere Abschnitte nicht mehr auf
  Fehlendes und Prüfwerte; der erste Eintrag des neuen hält den bestätigten Befund fest.
- **Beides** (`BOTH`) oder unklar: Ohne Angabe gilt `RESTORE_UNDECLARED`. Auch bei einem angegebenen Restore prüft PAM
  vor dem neuen Abschnitt, ob dem Protokoll etwas fehlt oder ein Prüfwert nicht passt. In beiden Fällen belegt es keine
  Geltung, und der Zeitraum bis zum Ausfall ist nicht gedeckt. Enden, Verbrauch, Verdacht, Sperren, Auslösungen, Lücken
  und ungültige Nachweise, die es nennt, zählen trotzdem. Der erste Eintrag des neuen Abschnitts hält den Befund fest;
  PAM nimmt ihn in die Lücke nach dem Restore auf (LH-FA-16.a). Mit deren Schließen haben ihn zwei Personen bestätigt,
  und PAM meldet ihn nicht erneut.
- **Unbekannter Mandant:** Kennt das Protokoll einen Mandanten, den die BLF nicht führt, meldet PAM das der Anwendung;
  ohne Mandant gibt es dort niemanden, dem es eskalieren könnte. Der Betreiber beendet dessen Zugänge im Ziel und
  entfernt die Einträge, bevor die Kennung wieder verwendet wird.

**Abschnitte des Protokolls:** Ein Restore macht vergebene Nummern wieder frei. Deshalb beginnt PAM in jedem
wiederhergestellten Mandanten je `restoreId` einmal einen neuen Abschnitt (`epoch`), vor jedem anderen Eintrag, und
ebenso nach der Bestätigung eines zurückgesetzten Protokolls.

- Der erste Eintrag nennt den vorigen Abschnitt, dessen letzte Nummer, deren Prüfwert und ob sein Zeitraum gedeckt war
  (unten). Einträge bis dorthin gelten beim Vergleich als bekannt.
- Mit der Freigabe der Restore-Sperre, sonst sofort, trägt PAM alles ein, was gilt, sperrt oder noch offen ist, und
  vermerkt den Abschnitt als vollständig. Bis dahin belegen auch die vorigen.
- Ein vollständiger Abschnitt ersetzt alle älteren für Geltung und Sperren: Was weder er noch ein späterer Eintrag
  nennt, gilt als beendet oder aufgehoben. Verbrauch, Enden, Auslösungen, Verdacht und Feststellungen aus älteren zählen
  weiter, solange sie aufbewahrt sind. War das Protokoll zurückgesetzt, trägt PAM auch diese aus dem eigenen Stand nach.

**Abgleich nach einem Restore:** PAM vergleicht jeden Gegenstand des wiederhergestellten Stands selbst mit dem Protokoll
und legt den Personen das Ergebnis vor:

| Protokoll | Folge |
|---|---|
| Geltung belegt, Prüfwert gleich, Zeitraum bis zum Ausfall gedeckt | gilt weiter, nach Prüfung wie beim Entstehen. Fehlt dem wiederhergestellten Stand eine Vorgabe oder Abbildung, die das Protokoll als geltend nennt, verlangt jede andere des Mandanten eine neue Freigabe (LH-FA-02.a) |
| Geltung belegt, Zeitraum bis zum Ausfall nicht gedeckt | Ein Grant gilt nur weiter, wenn eine Person ihn einzeln bestätigt. Regel, Vorgabe, Abbildung und Überprüfungsplan verlangen eine neue Freigabe, Bindung und Adapterinstanz einen anderen Beleg |
| Ende, Verbrauch oder Sperre belegt, gleich ob der wiederhergestellte Stand den Gegenstand kennt | beendet, verbraucht oder gesperrt; PAM setzt das selbst |
| Verdacht, Auslösung, Lücke oder ungültiger Nachweis belegt | PAM bildet den Gegenstand nach |
| Nicht belegt, oder der Prüfwert weicht ab | endet, gilt als verbraucht oder verlangt eine neue Freigabe, je nach Abschnitt |
| Geltung im Protokoll, aber nicht im wiederhergestellten Stand | wird nicht wiederhergestellt; ein Zugang, der daraus im Ziel bestehen kann, ist verbleibende Exposition |

- **Gedeckt** ist der Zeitraum bis zum Ausfall allein, wenn der letzte Eintrag vor dem Restore eine Schlussmarke ist und
  der Betreiber beim Start angibt, dass der Abschluss nach „Schreiben“, Nr. 5 vollständig war (`RecoveryDeclaration`,
  `SPEC-117`). Zählt für die Geltung noch ein früherer Abschnitt, muss auch dessen Zeitraum gedeckt gewesen sein, außer
  der jüngere nennt schon die Bestätigung des Gegenstands. Nach einem Absturz ist er nie gedeckt. Eine gewöhnliche Marke
  genügt nicht, weil danach noch etwas geschehen sein kann.
- **Nicht gedeckt** belegt das Protokoll auch nicht, dass etwas unterblieben ist: etwa dass ein Notfallziel ungenutzt
  blieb, niemand sonst eine Generation erhielt oder kein Verdacht gemeldet wurde.
- **Übergabe und Zulassung:** Sie gelten nach jedem Restore als verbraucht, sofern der Abgleich ihres Abschnitts nichts
  Strengeres sagt.
- **Anderer Beleg:** Was das Protokoll nicht belegt, kann eine Person mit einem anderen Nachweis außerhalb des
  Restore-Bereichs belegen, etwa einer Ausgabe des Audits. Eine andere bestätigt ihn. Eine Übergabe wird dadurch nie
  wieder nutzbar.
- **Verlorene Zugänge:** PAM liest jeden Teil, den der Eintrag nennt, im Ziel und entzieht, was es entziehen darf. Sonst
  gilt „Fehlen im Ziel feststellen“ (LH-FA-18.a).

**Aufbewahren:** Ein Eintrag bleibt, solange sein Gegenstand gilt oder offen ist, und danach mindestens `maxBackupAge`
(`SPEC-018`), also so lange, wie der Betreiber eine Sicherung noch einspielen kann. Eine ältere darf er nicht
einspielen; tut er es, gilt nichts als belegt. Danach entfernt PAM ihn. Beginn und Vollständigkeit eines Abschnitts
bleiben, solange er oder ein älterer andere Einträge führt; von den Marken genügt die letzte. Nach dem Löschen eines
Mandanten entfernt der Betreiber dessen Einträge; dabei bleibt nichts zurück, auch keine Nummern.

**Personen:** „Begünstigt“ gilt wie unter „Fehlen im Ziel feststellen“ (LH-FA-18.a). Die Freigabe der Restore-Sperre
regelt LH-FA-18.a.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Restore angeben, Abschluss vor dem Restore erklären | der Betreiber | – |
| Grant bei nicht gedecktem Zeitraum einzeln bestätigen | eine; eine andere gibt danach die Restore-Sperre frei | ausgeschlossen |
| Anderen Beleg vorlegen und bestätigen | zwei verschiedene | dürfen vorlegen, nicht bestätigen |
| Zurückgesetztes Protokoll bestätigen | zwei verschiedene | zulässig |

Ist der Zeitraum nicht gedeckt, können Angaben zu Begünstigten fehlen. Wer einen Grant oder einen anderen Beleg
bestätigt, erklärt dann ausdrücklich, nicht begünstigt zu sein, und PAM hält das fest (`SPEC-117`). Ist die Zuordnung
eines Workloads nicht lesbar, lehnt PAM ab (LH-FA-18.a, „Zuordnung nicht lesbar“).

**Audit:** PAM hält jeden Vergleich mit Ergebnis, jede Bestätigung mit Beleg, jeden beendeten Gegenstand und jeden neuen
Abschnitt des Protokolls fest.

**Grenzen:** Einen nicht angegebenen Restore erkennt PAM nur, wenn das Protokoll nicht mit zurückgesetzt ist und seit
der Sicherung etwas übertragen wurde. Bis zum Vergleich beim Start kann in diesem Fall ein Notfallzugriff nach einer
inzwischen zurückgezogenen Regel beginnen und ein vor dem Start gesendeter Aufruf noch wirken. Jede Installation braucht
ein eigenes Protokoll, auch eine Testinstallation aus einer Kopie der Daten.

### LH-FA-18.a — Einbindung eines Adapters

Das Verfahren, mit dem ein Consumer einen extern entwickelten Adapter einbindet und eine Zielbindung bis zur Freigabe
führt und in Betrieb hält. Es verfeinert zugleich, wie die Nachweise nach LH-FA-13 geprüft werden.

**Vertragsschnitt:** Open PAM ist in der BLF-Provisionierung die Fachdomäne `pam`. Auftrag, Lease, Schreibsperre,
Verifikation, Eigentum, Bestand und Wiederaufnahme dauerhafter Sollzustände liegen dort (`open-iam:SPEC-675` bis
`open-iam:SPEC-679`); PAM definiert sie nicht erneut. Ein Adapter besteht aus:

- dem **PAM-Profil** (`SPEC-001`), immer;
- der **Umgebungsabfrage** (`SPEC-002`), immer;
- der **Vorschauabfrage** (`SPEC-036`), wenn er die Übernahme vorhandener Ressourcen anbietet;
- dem **Connector** nach `TargetConnector` (`open-iam:SPEC-678`), wenn er eine Fähigkeit des Wegs `BLF` aus `SPEC-003`
  anbietet;
- den **spezialisierten Verträgen** für die Fähigkeiten des Wegs `PAM` aus `SPEC-003`, die er anbietet.

Ein Adapter ohne dauerhafte Sollzustände liefert keinen Connector, ein Adapter ohne Sitzungsfähigkeiten keine
Sitzungsoperationen.

**Pflichten der Fachdomäne:** PAM setzt aus `blf-provisioning-api` um:

- `ProvisioningAuthority` (`open-iam:SPEC-674` Nr. 3) mit je einer eigenen Berechtigung für jede `AuthorityOperation`
  außer `REMOVAL_CONFIRM`, das PAM niemandem erlaubt. `EXTENSION_HOLD`, `EXTENSION_RELEASE` und `ENVIRONMENT_CONFIRM`
  erhält allein die technische Identität, unter der PAM selbst arbeitet, keine Person; sie hat außerdem `READ`,
  `INVENTORY`, `RELEASE_REMOVAL` nur für `RELEASE` nach „Letzter Bedarf“ und `ORDER_DECISION`. Für `BINDING_BLOCK` ist
  sie nur berechtigt, um eine in PAM schon festgehaltene Sperre in der BLF umzusetzen. PAM nutzt `ORDER_DECISION` nur
  für `RESUME` einschränkender Aufträge und setzt diese Grenze vor dem Aufruf selbst durch, weil `ProvisioningAuthority`
  weder Entscheidung noch Auftragsart erfährt. `BINDING_PROPOSE` und `BINDING_APPROVE` erlaubt PAM nur für einen Aufruf,
  den es selbst aus einer Vorlage oder einem Freigabeantrag ausführt. `RESTORE_RELEASE` ist nur nach „Restore“ zulässig.
  Die folgenden erlaubt PAM nur für einen Aufruf, den es selbst nach seiner Prüfung für eine Person mit der jeweiligen
  Berechtigung ausführt:
  - `ADOPT` aus einem freigegebenen Übernahmeantrag (`SPEC-037`);
  - `ABSENCE_CONFIRM` nach „Fehlende Ressource nach einem Wechsel“;
  - `OWNERSHIP_RELEASE` nach „Übernahme einer vorhandenen Ressource“;
  - `IDENTITY_DISCLOSE` nach „Verlorene Kennung“;
  - `BINDING_RETIRE` bei Bindungen ohne BLF-Anteil;
  - `ORDER_DECISION` für eine Person nach „Fehlende Ressource nach einem Wechsel“, „Übernahme einer vorhandenen
    Ressource“, „Neuaufbau“ (LH-FA-18.b) und LH-FA-16.a, „Betriebssteuerung“;
  - `BINDING_ABANDON` nach „Mit Rest stilllegen“ (LH-FA-18.b);
- den **Aufbau** der Bedarfe nach `open-iam:SPEC-676` Nr. 1 a) (1): Nach dem Start übergibt PAM je Mandant alle lebenden
  Bedarfe aus seinem eigenen Bestand in einer konsistenten Transaktion. Kann PAM Bedarfe nicht vollständig ermitteln,
  meldet es das nach Nr. 1 c). Ohne den daraus entstehenden Vollständigkeitsbeleg hält die BLF Entzüge ohne Auftrag
  zurück; PAM führt jeden davon betroffenen Zugriff als verbleibende Exposition;
- `ReleaseCheck` nach dem Stand der letzten Aufzeichnung von PAM: `SUPERSEDED`, wenn PAM seither eine neuere Änderung
  führt; `RELEASED`, solange jede Freigabe gültig ist, auf der sie beruht; sonst `WITHDRAWN`. Eine Aufzeichnung ohne
  tragende Freigabe, etwa der Sollzustand nach dem letzten Entzug, ist `RELEASED`. Das gilt ebenso für eine Sollversion,
  die die BLF ohne neue Aufzeichnung ableitet, etwa nach einer Löschfreigabe (`open-iam:SPEC-674` Nr. 3 b)). Endet eine
  Freigabe, zeichnet PAM in derselben Transaktion den Sollzustand aus den verbleibenden Freigaben neu auf, damit der
  Entzug nicht mit dem alten Auftrag endet; die Ausnahme bei ausgefallenem Audit nennt LH-FA-16.a, „Ausfall“. Stellt
  erst `ReleaseCheck` den Ablauf fest, holt PAM das unmittelbar nach;
- `DriftHandler` mit den Antworten nach „Abweichungen“;
- `ConnectorAdmission` (`open-iam:SPEC-674` Nr. 3 g)) nach „Zulassung des Adapters“ und `SPEC-024`;
- `InitializationHoldCheck` (`open-iam:SPEC-674` Nr. 3 e)): Bei jeder Initialisierung nennt PAM für jede `ACTIVE`
  Bindung mit BLF-Anteil die Ursache `RECOVERY_CHECK_PENDING` und für jede andere mit einem Freigabeantrag in
  `EXECUTING` die Ursache `BINDING_REVALIDATION`. `RECOVERY_CHECK_PENDING` ist allein eine Ursache in der BLF, keine
  Freigabesperre. Ein Prozess beendet sie, sobald ein Vergleich mit dem Wiederherstellungsprotokoll, den er selbst nach
  seinem Start und nach dem Setzen der Ursache begonnen hat, ohne Befund ist (LH-FA-17.a), bei `RECOVERY_LOG_INVALID`
  also erst nach dem vollständigen neuen Abschnitt, oder sobald `RESTORE_UNDECLARED` oder `RESTORE_UNVERIFIED` an ihre
  Stelle getreten ist, und die BLF das Anhalten wegen jeder dann bestehenden Freigabesperre bestätigt hat, auch wegen
  `TARGET_ENVIRONMENT_STALE` oder `RESTORE_UNDECLARED`; vor dem Vergleich beendet es auch `BINDING_REVALIDATION` in der
  BLF nicht. Damit läuft nach einem Start keine Erweiterung, bevor PAM verglichen und die Zielumgebung gelesen hat.

**Freigabeantrag:** Nichts erweitert einen Zugang, bevor zwei verschiedene Personen denselben vollständigen Stand
gesehen und getragen haben. Freigabe, Bestätigung und Übernahme einer Konfiguration geschehen deshalb allein über einen
Antrag je Bindung (`SPEC-034`):

1. **Stellen.** Eine berechtigte Person stellt den Antrag. Er hält jeden Inhalt fest, auf dem die Entscheidung beruht,
   und ist danach unveränderlich. PAM zeigt ihr vorher die Unterschiede nach 2, erst nach der Vorlage in der BLF
   (Schritt 6), damit sie auch sieht, was die BLF dabei bestimmt. Mit dem Antrag übernimmt sie die Verantwortung für den
   ganzen Inhalt, auch für Teile, die andere eingebracht haben.
2. **Anzeigen.** PAM zeigt beiden Personen jeden Unterschied zum letzten freigegebenen Stand der Bindung, ohne einen
   solchen den ganzen Inhalt. Dazu zeigt PAM jede bestehende Freigabesperre. Zu jedem Unterschied nennt PAM, wer ihn
   wann eingebracht hat, und hebt hervor, was die freigebende Person selbst eingebracht hat. Ist die einbringende Person
   nicht bekannt, sagt PAM das.
3. **Entscheiden.** Eine andere berechtigte Person gibt genau diesen Antrag frei oder lehnt ihn ab. Ist eine Person auf
   beiden Seiten beteiligt, gilt `FOUR_EYES_VIOLATION`. Wer einen Inhalt eingebracht hat, darf freigeben, wenn eine
   andere Person den Antrag gestellt hat.
4. **Prüfen.** Unmittelbar vor der Wirkung vergleicht PAM jeden festgehaltenen Inhalt mit dem tatsächlichen Stand.
   Weicht einer ab oder ist die antragstellende Person nicht mehr berechtigt, ist der Antrag hinfällig
   (`APPROVAL_REQUEST_STALE`), und es ist ein neuer nötig. Ein neuer Entwurf oder ein neuer Nachweis, den der Antrag
   nicht nennt, berührt ihn nicht.

- **Person** ist der Mensch hinter einem Principal. Zwei Principals desselben Menschen gelten als eine Person. Wer in
  Vertretung handelt, zählt als er selbst und als die vertretene Person. PAM bestimmt sie beim Stellen und beim
  Entscheiden über das fachliche Subjekt des Principals (LH-FA-01). Eine technische Identität oder ein Principal ohne
  bestimmbare Person kann weder stellen noch freigeben.
- **Je Bindung** ist höchstens ein Antrag offen; ein neuer ersetzt ihn. Anträge für mehrere Bindungen kann eine Person
  in einem Schritt stellen oder freigeben; PAM prüft und hält jeden einzeln fest.
- **Vorher wirkt nur, was nichts erweitert.** Sperren und Entzüge brauchen keinen Antrag, und ein offener Antrag hält
  keinen Entzug an. Fehlt einem Entzug aber ein zählender Nachweis, etwa nach einer Änderung im Ziel, wartet er auf
  einen Antrag mit neuem Nachweis und ist bis dahin verbleibende Exposition. Auch nach einem Wechsel der Zugangsdaten
  oder des Artefakts laufen Entzüge schon vor der Bestätigung weiter.

Eine Übernahme verlangt einen eigenen Antrag je Ressource; für ihn gelten dieselben Regeln zu Personen („Übernahme einer
vorhandenen Ressource“). Für vier Arten von Entscheidungen gilt statt eines Antrags eine eigene Abgrenzung mit demselben
Code:

- **Freigabe nach einem Restore und Bestätigung eines nachgereichten Belegs:** Ausgeschlossen ist allein, wer beim
  Abgleich entschieden oder einen Nachweis oder Beleg vorgelegt hat.
- **`RESET_VALUE` und `RECREATE`** bei einer Abweichung: Ausgeschlossen ist, wer durch einen Grant an der Ressource
  begünstigt ist oder es bei der Meldung der Abweichung war. `REMOVE_SURPLUS` und `END_MISSING` schränken nur ein und
  sind nicht betroffen.
- **Feststellung, dass ein Zugang im Ziel fehlt:** Beide Personen sind verschieden, und keine ist begünstigt („Fehlen im
  Ziel feststellen“).
- **Stilllegung mit offenem Rest und Feststellung, dass ein alter Aufruf oder Vorgang nicht mehr wirken kann:** Beide
  Personen sind verschieden, und keine ist begünstigt („Mit Rest stilllegen“, LH-FA-18.b).

**Eingabe:** die Adapter der Komposition, die Adapterquelle des Betreibers mit Freigaben (`SPEC-004`) und Sperren
(`SPEC-024`), Zielinstanzen und Adapterinstanzen (`SPEC-005`), Zielbindungen und Nachweise (`SPEC-006`) und die
Betriebsgrenzen (`SPEC-018`). **Ausgabe:** je Zielbindung der Zustand `ACTIVE` oder eine Abweisung mit Fehler-Code (§4).
**Schritte:**

1. **Einbindung.** Der Consumer übergibt jeden Adapter ausdrücklich an die PAM-Komposition: seine Beschreibung als
   Daten, die Artefaktdatei, eine Funktion, die ihn erzeugt (`SPEC-001`), und Zeitgrenzen und Transporteinstellungen des
   Betreibers (`SPEC-005`). Einem Adapter mit Connector gibt er beim Erzeugen auch einen eigenen `SecretProvider` für
   die Aufträge der BLF (`SPEC-005`); fehlt dieser, scheitern die Aufträge, und PAM kann das beim Start nicht erkennen.
   Außerdem bindet er den `SecretProvider` für die Aufrufe von PAM (`SPEC-043`) und die `TransportSecurityFactory` der
   BLF ein; fehlt eines davon, ist die Komposition nicht betriebsbereit (`PORT_NOT_CONFIGURED`). Das Framework entdeckt
   Adapter nicht selbständig, etwa über Klassenpfad-Scan oder Service-Loader. In PAM kommt jede Adapterkennung
   (`connectorId`) genau einmal vor; verglichen wird die Kennung, nicht der Artefaktname. In einer gemeinsamen
   Komposition nennt der Consumer auch die Adapter der anderen Domänen. Dieselbe Kennung ist dort zulässig, wenn Version
   und Prüfwert des Artefakts gleich sind. Jeder andere Fall ist `PAM_ADAPTER_DUPLICATE`; die Komposition ist dann nicht
   betriebsbereit.
2. **Adapterprüfung.** PAM prüft die Beschreibung jedes Adapters, bevor es dessen Connector als `DeferredConnector` an
   die BLF-Komposition weitergibt (`open-iam:SPEC-678` Nr. 1). Code des Adapters läuft dabei nicht:
   - `pamContractVersion` hat dieselbe Major-Version wie der PAM-Portvertrag der Installation und keine höhere
     Minor-Version, und die laufende PAM-Version liegt im Bereich `pamCompatibility`;
   - `targetKind` des Connectors ist gleich der Adapterkennung. Je Fachdomäne und `targetKind` bindet eine Anwendung
     höchstens eine Connector-Umsetzung ein; diese kann beliebig viele Zielsysteme und Mandanten bedienen
     (`open-iam:SPEC-678` Nr. 1). Mit eigenem `targetKind` je Adapter sind auch verschiedene Adapter für dasselbe
     Produkt nebeneinander einbindbar.

   Ein abgewiesener Adapter wird nicht eingebunden; die Installation startet, und andere Adapter bleiben nutzbar. Seine
   `ACTIVE` Bindungen erhalten die Freigabesperre `PORT_NOT_CONFIGURED`. Die BLF behält für sie Zustand und
   Revisionsstand und schreibt nicht (`open-iam:SPEC-675` Nr. 3 b)). Auch Entzüge laufen ohne den Adapter nicht; PAM
   führt sie als verbleibende Exposition und eskaliert sie. Ist derselbe Adapter mit freigegebener Version wieder
   eingebunden und zugelassen, laufen sie weiter. Weicht der Prüfwert seines Artefakts von `approvedArtifactDigest` der
   Bindung ab, tritt `ADAPTER_ARTIFACT_CHANGED` hinzu.

   Ob ein eingebundener Adapter aufgerufen werden darf, entscheidet nicht der Start, sondern vor jedem Aufruf „Zulassung
   des Adapters“. Eine nicht lesbare Adapterquelle hindert den Start deshalb nicht.
3. **Instanzen anlegen.** Eine Adapterinstanz verbindet genau einen Adapter, eine Zielinstanz und einen Mandanten mit
   eigener Konfiguration und eigenen, vom Betreiber zugeordneten Zugangsdaten. Mehrere Instanzen desselben Adapters und
   Instanzen verschiedener Adapter an derselben Zielinstanz sind zulässig. Der Adapter ist je Komposition ein Objekt;
   die Instanz ist seine Konfiguration und erreicht ihn je Aufruf über die Bindung (`SPEC-005`).
4. **Bindung vorlegen.** Eine Zielbindung (`SPEC-006`) nennt genau eine Adapterinstanz. Fehlt die Angabe, bezeichnet sie
   keine vorhandene Instanz oder gehört die Instanz einem anderen Mandanten, gilt `PAM_INSTANCE_MISMATCH`; PAM wählt
   keine Instanz aus. Verlangt die Bindung eine Fähigkeit des Wegs `BLF`, legt PAM unter derselben `bindingId` ein
   BLF-`TargetBinding` über `proposeBinding` vor (`open-iam:SPEC-675` Nr. 5), mit `confirmationMaxAge` gleich
   `maxEnvironmentAge` (`SPEC-018`). `configurationDigest` ist der Prüfwert der Fassung, die geprüft wird. Die Vorlage
   einer Bindung, die in der BLF `ACTIVE` ist, steht dort als neue Fassung neben der geltenden; bis zur Freigabe gilt
   allein die geltende, und Entzüge laufen weiter (`open-iam:SPEC-675` Nr. 5 a)). PAM ändert mit ihr nur
   `configurationDigest` und `confirmationMaxAge`; ihre Änderung beginnt mit dem Freigabeantrag (Schritt 6). `endpoint`
   ist der der Zielinstanz, `classes` sind die der Bindung. Die Ressourcenklassen schlägt das Profil vor. Wer freigibt,
   bekommt sie vollständig angezeigt und gibt sie mit der Bindung frei. Ohne Nachweis (`NoAccessEffect`, `SPEC-006`)
   sind `presenceGrants`, `membersGrant` und `grants` `true`; `narrowToWide` ordnet Werte nur, soweit ein Nachweis die
   Reihenfolge belegt.

   **Bindung ohne BLF-Anteil.** Verlangt die Bindung keine Fähigkeit des Wegs `BLF`, legt PAM ihren Bereich unter
   derselben `bindingId` als Zielbindung ohne Klassen vor (`open-iam:SPEC-675` Nr. 3): `classes` und `scope.classes`
   sind leer, `configurationDigest`, `confirmationMaxAge` und `replaces` fehlen. Die Klassen des Wegs `PAM` führt PAM
   allein. So prüft die BLF auch diesen Bereich auf Überschneidung. Auf dem Weg `PAM` nutzt PAM ihn nur, solange
   `binding` die Bindung unmittelbar vor dem Vorgang als `ACTIVE` zeigt; nennt sie den Grund `RESTORE`, sind nur Entzüge
   zulässig. Zeigt die BLF sie `BLOCKED`, setzt PAM sie auch bei sich auf `BLOCKED`; ist der Stand nicht lesbar, beginnt
   PAM nichts. In beiden Fällen entstehen keine neuen Zugriffe, und nicht ausführbare Entzüge sind eskalierte
   Exposition. Vorlage und Freigabe folgen Schritt 6, Sperre und Stilllegung `blockBinding` und `retireBinding` wie bei
   jeder anderen; vor der Stilllegung beendet PAM alle Zugriffe, weil die BLF das nicht prüft; mit offenen Vorgängen
   gilt „Bindung ohne BLF-Anteil mit Rest“ (LH-FA-18.b). Zwischen einer Bindung mit und einer ohne BLF-Anteil gibt es
   keine Nachfolge, nur den Neuaufbau (LH-FA-18.b).

   **Kein Entzug darf Zugang öffnen.** Bei manchen Zielen gilt eine leere Liste oder ein fehlender Wert als „für alle
   erlaubt“. PAM legt eine Klasse deshalb nur vor, wenn nachgewiesen ist, dass das Entfernen nichts öffnet; sonst ist
   die Bindung `REMOVAL_GRANTS_ACCESS`. Die Klasse trägt dann `absenceGrants = false`, `memberRemovalGrants = NEVER` und
   für jedes Feld mit `grants` `removalGrants = NEVER`. Ausgenommen sind **Begrenzungsfelder**, etwa ein Ablauf oder
   eine Liste gesperrter Operationen: Ihr Fehlen erweitert, sie tragen `ALWAYS`. Dafür ist nachgewiesen, dass ihre Werte
   selbst niemandem Zugang geben (`LIMIT`); eine Liste erlaubter Benutzer ist kein Begrenzungsfeld. PAM entfernt ihren
   Wert nur, wenn eine gültige Freigabe den Zugang ohne diese Begrenzung trägt.

   **Nichts Unbeteiligtes ändern.** Die BLF lässt eine Operation nur zu, wenn nachgewiesen ist, dass sie nichts ändert,
   was sie nicht nennt (`open-iam:SPEC-678` Nr. 1): Eine Anlage überschreibt nie ein vorhandenes Objekt, das Angelegte
   ist von einem später gleich benannten unterscheidbar, und eine Änderung lässt etwa das Passwort unberührt. Fehlt ein
   solcher Nachweis, bietet PAM die Operation nicht an. Das kann auch Sperren und Entziehen treffen. PAM gibt eine
   Operation, die Zugang herstellt, deshalb nur frei, wenn auch eine nachgewiesen ist, die ihn wieder entzieht, notfalls
   das Löschen; sonst gilt `CAPABILITY_NOT_EVIDENCED`.

   **Startpasswort.** Lehnt ein Ziel die Anlage eines Kontos ohne Passwort ab, erzeugt der Connector ein zufälliges, das
   er niemandem mitteilt und nicht behält (`open-iam:SPEC-678` Nr. 2). Die BLF nennt die betroffenen Klassen in
   `initialSecretClasses`; beide Personen des Freigabeantrags bekommen sie mit dieser Bedeutung angezeigt. Das Konto ist
   nach der Anlage aktiv, aber mit diesem Passwort kann sich niemand anmelden. Ein nutzbares Passwort setzt PAM erst
   nach verifizierter Anlage über den Weg `PAM`. Bis ein abgeschlossener Wechsel den Anlass `INITIAL` erfüllt hat
   (LH-FA-07.a), gilt ein Grant, der ein solches Passwort braucht, nicht als bereit.
5. **Eignungsprüfung.** PAM liest die Zielumgebung über die Umgebungsabfrage und prüft jede verlangte Fähigkeit je
   Ressourcenklasse und Operation gegen Profil und Nachweise (`SPEC-003`, `SPEC-006`). Für die Garantien des
   `ConnectorDescriptor` gelten zusätzlich die Nachweise nach `open-iam:SPEC-678` Nr. 2, je Fassung der Konfiguration;
   der Betreiber übergibt sie der BLF mit der Komposition. Wie lange er sie vorhält, sagt `SPEC-005`. Eine gesperrte
   Adapterinstanz und ein Adapter, den die Adapterquelle nicht gerade als zugelassen bestätigt (`SPEC-024`), bestehen
   die Prüfung nicht.
6. **Freigabe** über einen Freigabeantrag der Art `APPROVAL`. PAM verlangt beim Stellen und unmittelbar vor der Freigabe
   eine bestandene Eignungsprüfung mit dem Inhalt des Antrags und vollständige Betriebsgrenzen, sonst
   `OPERATING_LIMITS_MISSING`.
   - PAM legt die Bindung vor dem Stellen eines Antrags der Art `APPROVAL` oder, mit BLF-Anteil, `CONFIGURATION` unter
     der Identität der antragstellenden Person über `proposeBinding` vor; so vergleicht die BLF dieselben zwei Personen
     wie PAM. Danach liest PAM über `binding`, was dort freizugeben ist, klärt damit auch einen noch offenen Ausgang der
     vorigen Freigabe und zeigt es ihr mit den Unterschieden. Der Antrag nennt den Revisionsstand dieser Vorlage; eine
     spätere Vorlage ersetzt ihn (`SUPERSEDED`), auch wenn danach kein neuer Antrag folgt. Ist schon ein Antrag offen,
     weist PAM deshalb vorher darauf hin, von wem er stammt, und legt erst nach ausdrücklicher Bestätigung vor. Solange
     ein Antrag in `EXECUTING` ist, legt PAM nichts vor.
   - Ist die Bindung in der BLF `ACTIVE` und ihr Inhalt dort unverändert, etwa wenn nur `required` oder `removeSurplus`
     wechselt, führt die BLF keine vorgelegte Fassung; dann gibt allein PAM frei. Bleibt eine vorgelegte Fassung nach
     einem erledigten Antrag stehen, wirkt sie nicht; die nächste Vorlage ersetzt sie. Ein anderer Bereich oder andere
     Klassen verlangen eine Ablösung (LH-FA-18.b).
   - Nennt die vorgelegte Fassung eine Klasse in `unguardedClasses`, führt die BLF dort nur Entzüge aus
     (`open-iam:SPEC-677` Nr. 2 e)). Verlangt `required` für diese Klasse eine andere Operation, ist das
     `CAPABILITY_NOT_EVIDENCED`.
   - Die Überschneidung prüft die BLF bei der Freigabe jeder Bindung, mit und ohne BLF-Anteil, über alle Mandanten und
     Fachdomänen (`open-iam:SPEC-675` Nr. 3 a)). Eine Überschneidung ohne nachgewiesene Koordination ist
     `BINDING_OVERLAP`; weder PAM noch die Personen erfahren, wer den Bereich belegt. Für einen gemeinsam genutzten
     Bereich tragen alle Bindungen von Anfang an dieselbe `coordinationRef`; den Beleg der Koordination prüft der
     Betreiber. Gegen einen nach „Mit Rest stilllegen“ (LH-FA-18.b) noch belegten Bereich hilft sie einer neuen Bindung
     nicht.
   - `unprovenOperations` nennt je Klasse die freigegebenen Operationen ohne Nachweis (`open-iam:SPEC-675` Nr. 3); beide
     Personen bekommen sie angezeigt. Sie hindern die Freigabe in der BLF nicht, aber die BLF führt sie nur aus, wenn
     sie einschränken und der Nachweis inzwischen vorliegt. Verlangt `required` eine davon oder ist es die einzige, die
     einen Zugang entzieht, ist das `CAPABILITY_NOT_EVIDENCED`. Ändert sich die Liste bis zur Freigabe, weist die BLF
     diese mit `CAPABILITY_MISSING` ab, und es ist eine neue Vorlage nötig; ebenso, damit ein nachgereichter Nachweis
     Erweiterungen trägt.
   - Vor der erneuten Freigabe einer Bindung setzt PAM die Freigabesperre `BINDING_REVALIDATION` mit ihrer Wirkung auf
     offene Aufträge. Erst danach wird die Bindung `ACTIVE`; „Nach erneuter Freigabe“ regelt die Prüfung ihrer Grants.
   - PAM verlangt, dass `binding` keinen Befund nennt, den diese Freigabe nicht behebt, und mit BLF-Anteil eine
     Zugangskennung (`SPEC-005`). Führt die BLF eine vorgelegte Fassung, ruft PAM danach `approveBinding` mit dem
     Revisionsstand aus dem Antrag und unter der Identität der freigebenden Person auf. Lehnt die BLF ab, ist nichts
     freigegeben; der Antrag bleibt offen, solange sein Inhalt stimmt. Die Freigabe löscht die Umgebungsbestätigung der
     BLF; erweiternde Aufträge laufen erst, wenn PAM sie erneuert (Schritt 9). Die BLF prüft Vier-Augen-Prinzip,
     Connector-Identität und -Version sowie Überschneidungen über alle Fachdomänen. Sie vergleicht Endpunkt, Teile und
     Klassen unabhängig von `targetKind`; zwei Adapter an derselben Zielinstanz brauchen deshalb nachweislich getrennte
     Bereiche oder eine nachgewiesene gemeinsame Koordination.
   - **Unbekannte Antwort der BLF:** Vor dem ersten Aufruf hält PAM die Entscheidung am Antrag fest (`EXECUTING`);
     `commandId` ist dessen `requestId`. Ab dann ist er weder zurückziehbar noch ersetzbar.
     - Vor jeder Wiederholung prüft PAM alles wie vor dem ersten Aufruf, auch Sperren von Adapter und Adapterinstanz.
       Besteht der Antrag die Prüfung, wiederholt PAM den Aufruf mit derselben `commandId`. Hat schon der erste gewirkt,
       liefert die BLF dessen Ergebnis (`open-iam:SPEC-443` Nr. 4).
     - Besteht er sie nicht oder wird die Wiederholung abgewiesen, wiederholt PAM nicht weiter und liest über `binding`,
       ob ein Aufruf gewirkt hat. Wenn nicht, ist der Antrag hinfällig. PAM liest dann weiter, bis die Bindung neu
       vorgelegt ist; ein verspätet wirkender Aufruf zählt wie ein erfolgreicher.
     - Ob ein Aufruf gewirkt hat, sagt `approvedVersion` aus `binding` im Vergleich mit `blfVersion` des Antrags
       (`open-iam:SPEC-675` Nr. 5 f)):
       - Gleich: Er hat gewirkt.
       - Leer oder kleiner: Er hat nicht gewirkt. Steht die Vorlage mit diesem Stand noch, kann er noch wirken, sonst
         nicht mehr.
       - Größer: Eine spätere Freigabe hat gewirkt; über den Antrag sagt das nichts. Dazu kommt es nicht, weil PAM den
         Ausgang klärt, bevor es für dieselbe Bindung die nächste Freigabe ausführt: Eine neue Vorlage ersetzt die alte,
         danach steht er fest.
     - Nach einem Restore ist auch ein Antrag in `EXECUTING` hinfällig. PAM vergleicht vorher einmal; das ist
       zuverlässig, weil Antrag und BLF-Bindung aus derselben Sicherung stammen und kein Aufruf den Neustart überdauert.
     - Hat ein Aufruf gewirkt, ist der Antrag ausgeführt, bei einer Nachfolge samt Übergang. Den Zustand der Bindung
       übernimmt PAM danach aus `binding`, nicht aus der wiederholten Antwort. Eine inzwischen entstandene Sperre der
       Bindung oder ihrer Adapterinstanz setzt PAM sofort um; für eine Adaptersperre gilt „Zulassung des Adapters“.
     - Bis zur Klärung bleibt `BINDING_REVALIDATION` bestehen.
   - Ohne BLF-Anteil prüft die BLF Personen und Überschneidung; Adapterkennung, Version, Konfiguration und Nachweise
     prüft allein PAM.

   **Nach erneuter Freigabe:** Die Freigabe gilt zugleich als Bestätigung für alle Sperrgründe mit diesem Ende, die der
   Antrag nennt; `BINDING_RETIRING` kann er nicht nennen. Sobald die Bindung `ACTIVE` ist, gilt:
   - Entzüge der BLF, die in `QUARANTINED` stehen, nimmt PAM nach „Wiederaufnahme von Entzügen“ wieder auf.
   - PAM prüft jeden Grant der Bindung nach Schritt 7. Durchgefallen ist er nur mit einem der Codes, die LH-FA-10.a zu
     `onConditionLost` nennt; dann wird sein bestehender Zugriff nach seiner Entzugsvorgabe behandelt. Andere
     Freigabesperren bleiben dabei außer Betracht. Sind Zielumgebung, Betriebsgrenzen oder Zeit nicht feststellbar, wird
     die Prüfung nachgeholt.
   - `BINDING_REVALIDATION` endet, wenn jeder Grant geprüft ist.
7. **Prüfung je Grant.** Bevor PAM einen Grant für eine Bindung freigibt oder eine erweiternde Vorgabe dafür
   aufzeichnet, müssen alle Bedingungen gelten:
   - Die Bindung ist `ACTIVE` und trägt keine Freigabesperre.
   - Jede Bedingung des Grants, etwa MFA, Sitzungsaufzeichnung, absoluter Ablauf oder Verbot der Offenlegung, ist
     durchgesetzt, sonst `GRANT_CONDITION_NOT_ENFORCED`. Die freigegebene Abbildung des Grants nennt je Bedingung die
     Bindung, die sie durchsetzt; `RIGHTS_BOUNDED` weist jede beteiligte Bindung für sich nach (LH-FA-05.a). Dort steht
     sie als Fähigkeit für die betroffene Klasse und Operation in `required` und ist durch einen zählenden Nachweis
     belegt.
   - Nutzt der Grant mehrere Bindungen, ist für jede andere Bindung belegt, dass ihr Zugang nur zusammen mit der
     durchsetzenden nutzbar ist, etwa durch `EXCLUSIVE_SESSION_PATH` oder `NO_CREDENTIAL_DISCLOSURE`. Sonst muss sie die
     Bedingung selbst durchsetzen.
   - Die Zielumgebung wurde unmittelbar davor gelesen und entspricht der freigegebenen. Eine ältere Lesung genügt nicht.
   - Die Betriebsgrenzen sind vollständig, sonst `OPERATING_LIMITS_MISSING`.
   - Die Vorgabe verletzt keine Einschränkung des Profils, sonst `CAPABILITY_RESTRICTED`.
8. **Betrieb.** Jede Operation läuft über die Adapterinstanz ihrer Bindung und wird nie an eine andere umgeleitet.
   Benötigt ein Grant Fähigkeiten mehrerer Adapter, nutzt er mehrere Bindungen. Fähigkeiten des Wegs `PAM` laufen nicht
   als BLF-Auftrag, werden nicht automatisch wiederholt und beginnen nur bei `ACTIVE` Bindung. Stellen sie einen Zugang
   her oder erweitern sie ihn, darf außerdem keine Freigabesperre bestehen.
9. **Neubewertung.** PAM liest die Zielumgebung beim Start, bei jedem Bestands- und Driftlauf und sonst so oft, dass die
   letzte Lesung nie älter als `maxEnvironmentAge` und bei BLF-Anteil nie älter als `confirmationMaxAge` der Bindung
   ist. Ändert der Betreiber `maxEnvironmentAge`, gilt der neue Wert in PAM sofort, in der BLF ab der nächsten Freigabe
   der Art `APPROVAL`. Bei einer laufenden Bindung hält PAM die Erweiterungen bis dahin selbst nach dem neuen Wert an;
   nur wenn PAM ausfällt, gilt in der BLF noch der alte. Befunde führen zu Freigabesperren nach folgender Tabelle. Ein
   Befund mit der Ursache oder Reichweite `INSTANCE` oder der Ursache `UNKNOWN` betrifft nur Bindungen, die die gelesene
   Fassung der Konfiguration nutzen. Eine Lesung mit einem Entwurf zählt allein für dessen Übernahme und setzt keine
   Sperre. Gelingt eine Lesung, entspricht sie der freigegebenen Umgebung und trägt eine Bindung mit BLF-Anteil keine
   Freigabesperre, meldet PAM der BLF den Zeitpunkt der Lesung über `confirmEnvironment`. Bleibt die Meldung länger als
   `confirmationMaxAge` aus, hält die BLF erweiternde Aufträge von selbst an (`open-iam:SPEC-677` Nr. 6).

| Befund | Freigabesperre für | Code | Ende |
|---|---|---|---|
| Adapter nicht eingebunden (Schritt 2) | Bindungen dieses Adapters | `PORT_NOT_CONFIGURED` | selbsttätig |
| Adaptersperre offen (`SPEC-024`) | Bindungen dieses Adapters in jedem Mandanten | `PAM_ADAPTER_BLOCKED` | selbsttätig |
| Keine gültige Adapterfreigabe (`SPEC-004`) | Bindungen dieses Adapters in jedem Mandanten | `PAM_ADAPTER_NOT_APPROVED` | selbsttätig |
| Adapterquelle nicht lesbar (`SPEC-024`) | Bindungen dieses Adapters | `PAM_ADMISSION_UNAVAILABLE` | selbsttätig |
| Adapter lässt sich nicht erzeugen oder weicht von seiner Beschreibung ab (`SPEC-001`) | Bindungen dieses Adapters | `PAM_ADAPTER_UNUSABLE` | selbsttätig |
| Lesung fehlt seit dem Start oder ist zu alt | jede betroffene Bindung | `TARGET_ENVIRONMENT_STALE` | selbsttätig |
| `UNREADABLE` mit Ursache `UNKNOWN`, außer mit Code `TRANSPORT_NOT_SECURED` | Bindungen der Adapterinstanz mit der Einstellung dieser Lesung (`SPEC-005`) | `TARGET_ENVIRONMENT_UNREADABLE` | selbsttätig |
| `UNREADABLE` mit Ursache `INSTANCE` | Bindungen der Adapterinstanz mit der Einstellung dieser Lesung | `ADAPTER_INSTANCE_UNAVAILABLE` | selbsttätig |
| `UNREADABLE` mit Code `TRANSPORT_NOT_SECURED` | Bindungen der Adapterinstanz mit der Einstellung dieser Lesung | `TRANSPORT_NOT_SECURED` | selbsttätig |
| Zuordnung der Zugangsdaten in der BLF fehlt | betroffene Bindung | `BINDING_VIOLATION` | selbsttätig |
| BLF meldet `CAPABILITY_MISSING` für die geltende Fassung | betroffene Bindung | `CAPABILITY_MISSING` | selbsttätig |
| Zielinstanz beim Start nicht übergeben oder mit anderem Endpunkt (`SPEC-005`) | Bindungen der Adapterinstanz | `PAM_INSTANCE_MISMATCH` | selbsttätig |
| Ausfall der Zielinstanz | Bindungen der Zielinstanz | `TARGET_INSTANCE_UNAVAILABLE` | selbsttätig |
| Betriebsgrenzen fehlen oder sind ungültig | alle Bindungen | `OPERATING_LIMITS_MISSING` | selbsttätig |
| Zeitabweichung über `maxClockSkew` oder nicht bestimmbar | alle Bindungen | `CLOCK_SKEW_EXCEEDED` | selbsttätig |
| Erneute Freigabe oder Übernahme, Grants noch nicht geprüft | diese Bindung | `BINDING_REVALIDATION` | mit der Prüfung (Schritt 6) |
| Merkmal mit Reichweite `TARGET` weicht ab | Bindungen der Zielinstanz | `TARGET_ENVIRONMENT_CHANGED` | Bestätigung |
| Merkmal mit Reichweite `INSTANCE` weicht ab | Bindungen der Adapterinstanz | `TARGET_ENVIRONMENT_CHANGED` | Bestätigung |
| Instanz gesperrt oder Zugangsdaten geändert | Bindungen der Adapterinstanz | `ADAPTER_INSTANCE_CHANGED` | Bestätigung |
| Artefakt des Adapters geändert bei gleicher Version | Bindungen dieses Adapters | `ADAPTER_ARTIFACT_CHANGED` | Bestätigung |
| Restore erkannt, aber nicht angegeben (LH-FA-17.a) | alle Bindungen des Mandanten | `RESTORE_UNDECLARED` | mit der Angabe, nachdem `RESTORE_UNVERIFIED` gesetzt ist |
| Restore angegeben | alle Bindungen | `RESTORE_UNVERIFIED` | mit dem Abgleich („Restore“) |
| Nachweis abgelaufen, zu alt oder nicht mehr passend | betroffene Bindung | `CAPABILITY_NOT_EVIDENCED` | Bestätigung |
| Ablösung oder Stilllegung mit Rest begonnen (LH-FA-18.b) | abzulösende oder stillzulegende Bindung | `BINDING_RETIRING` | Stilllegung oder Bestätigung des Abbruchs; an einer gesperrten Bindung der Abbruch selbst |

**Ausfall der Zielinstanz:** Er steht fest, wenn eine Umgebungsabfrage die Ursache `TARGET` meldet. Bei `UNKNOWN` liest
PAM sofort über alle anderen Adapterinstanzen und Einstellungen (`SPEC-005`) dieser Zielinstanz; liefert keine Lesung
`READ`, gilt der Ausfall ebenfalls als festgestellt. Eine Lesung mit `TRANSPORT_NOT_SECURED` stellt keinen Ausfall fest
und löst dieses Lesen nicht aus: Das Ziel kann erreichbar sein, und allein die Verbindung ist nicht gesichert. Lesen
alle anderen vergeblich und ist eine davon daran gescheitert, gilt der Ausfall nicht als festgestellt.

**Entstehen und Ende:** Eine Freigabesperre steht allein an der Bindung. Ein Befund an Ziel- oder Adapterinstanz trägt
sie in jede dann betroffene Bindung ein; danach endet sie in jeder Bindung unabhängig von den anderen. Beim Start setzt
PAM `TARGET_ENVIRONMENT_STALE` für jede `ACTIVE` Bindung vor jeder anderen Arbeit; die BLF hält deren Erweiterungen
schon seit der Initialisierung an (`InitializationHoldCheck`). Bereits bestehende Sperren behalten Code und Ende.

- **Selbsttätig** endet eine Sperre, wenn ihr Befund nicht mehr besteht, eine neue Lesung gelingt und der freigegebenen
  Umgebung entspricht und alle Nachweise zählen. Weicht die Lesung ab, tritt `TARGET_ENVIRONMENT_CHANGED` hinzu.
- **Mit Bestätigung** endet sie über einen Freigabeantrag der Art `CONFIRMATION`, der sie nennt, nach einer erneut
  bestandenen Eignungsprüfung. `approvedEnvironment`, `approvedSecretRevision`, `approvedAccessId`,
  `approvedArtifactDigest` und `approvedEvidence` nehmen die Werte des Antrags an; `approvedConfigDigest` ändert die
  Bestätigung nicht; ihn setzen allein die Freigabe und die Übernahme nach „Geänderte Konfiguration“. Nach einem Wechsel
  der Zugangsdaten umfasst die Bestätigung, dass das neue Konto mindestens die Rechte hat, unter denen die Nachweise
  entstanden sind, auch die Leserechte; die neue `accessId` erfüllt die Bedingungen aus `SPEC-005`, sonst gilt
  `PAM_INSTANCE_MISMATCH`. Nach einer Änderung des Artefakts umfasst sie, dass die Nachweise auch für das neue Artefakt
  gelten.

**Neue Nachweise** zählen erst, wenn ein Freigabeantrag sie nennt und freigegeben ist. Dafür genügt ein Antrag der Art
`CONFIRMATION` ohne Sperrgrund. Vor dem Ablauf eines Nachweises gestellt und freigegeben, verhindert er die Sperre
`CAPABILITY_NOT_EVIDENCED`.

Mehrere Sperrgründe bestehen nebeneinander, jeder endet für sich. Vor dem Ende des letzten prüft PAM jeden Grant der
Bindung erneut (Schritt 7, ohne die Bedingung zur Freigabesperre) und zeichnet den Sollzustand aus den dann gültigen
Freigaben auf, soweit er sich ändert.

**Wirkung einer Freigabesperre:**

- **Neue Zugriffe:** PAM erteilt für die Bindung keine neue Freigabe, beginnt keine erweiternde Operation des Wegs `PAM`
  und gibt keinen noch unvollständigen Grant als bereit aus. Bestehende Zugriffe werden nach ihrer Entzugsvorgabe
  behandelt (LH-FA-10).
- **Offene Aufträge der BLF:** PAM hält die Erweiterungen der Bindung über `holdExtensions` an, mit dem Code der Sperre
  als Ursache. Erweiternde Aufträge warten dann in `HELD`; einschränkende und neutrale laufen weiter
  (`open-iam:SPEC-677` Nr. 6), soweit der Adapter zugelassen ist („Zulassung des Adapters“). Die BLF-Bindung bleibt
  `ACTIVE`. `ReleaseCheck` meldet wegen einer Freigabesperre nie `WITHDRAWN`, denn das beendete auch den einschränkenden
  Auftrag derselben Sollversion.
- **Ende:** PAM entfernt eine Ursache über `releaseExtensions` erst, wenn die Sperre in PAM beendet ist; für die letzte
  steht der neu geprüfte Sollzustand dann schon fest. Beim Start gleicht PAM die Ursachen mit `holds` ab: Fehlende setzt
  es sofort. Erst danach entfernt es überzählige auf demselben Weg. `RECOVERY_CHECK_PENDING` und
  `INITIALIZATION_CHECK_FAILED`, das die BLF setzt, wenn PAM bei der Initialisierung nicht antworten konnte, entfernt es
  erst nach dem Vergleich (`InitializationHoldCheck`).
- **Verengung, die die BLF erweiternd nennt,** etwa ein früherer Ablauf: Sie wartet mit. PAM führt den Unterschied als
  verbleibende Exposition und eskaliert ihn. Endet die Freigabe selbst, entzieht PAM den Zugang ganz.
- **Entzüge:** PAM zeichnet sie weiter auf. Die BLF führt sie nur aus, wenn die Operation für Connector-Version,
  Zielproduktversion und Konfiguration belegt ist; sonst endet der Auftrag mit `CAPABILITY_MISSING` in `QUARANTINED`
  (`open-iam:SPEC-677` Nr. 2 e)). Fehlt der BLF jeder Nachweis für die geltende Fassung der Konfiguration, wartet er mit
  demselben Code (dort Nr. 2 a)). Für den Weg `PAM` gilt dieselbe Voraussetzung. Ein nicht ausführbarer Entzug ist
  verbleibende Exposition und wird eskaliert.
- **Entzüge nach einem Wechsel der Zugangsdaten** laufen weiter, nach einem Wechsel der Adapterversion erst ab der
  erneuten Freigabe (LH-FA-18.b). Sieht das neue Konto oder die neue Version einen Zugang nicht, den die vorige sah,
  gilt der Entzug dadurch nicht als erfüllt, außer zwei Personen haben die Abwesenheit der Ressource bestätigt
  (`open-iam:SPEC-677` Nr. 4).
- **Grenze:** Die Sperre in PAM und das Anhalten in der BLF sind zwei Transaktionen. PAM wiederholt `holdExtensions`,
  bis es gelingt; dazwischen und durch einen schon freigegebenen Aufruf kann eine genehmigte Erweiterung noch wirken.
  Bleibt das Anhalten aus, endet das Fenster spätestens mit `confirmationMaxAge`. Einen so entstandenen Zugang behandelt
  PAM wie jeden bestehenden.

**Wiederaufnahme von Entzügen:** Steht ein einschränkender Auftrag in `QUARANTINED`, gleich aus welchem Grund, nimmt PAM
ihn unter seiner technischen Identität über `RESUME` wieder auf, außer einem Auftrag mit `adoption`, solange seine
Übernahme offen ist, und außer an einer Bindung ab der letzten Prüfung in Nr. 1 von „Mit Rest stilllegen“ (LH-FA-18.b)
bis zu deren Abbruch: sobald die Ursache behoben ist, nach jeder erneuten Freigabe und sonst nach jeder gelungenen
Lesung der Zielumgebung, höchstens einmal je `maxEnvironmentAge`. Andere Freigabesperren hindern das nicht. Ist die
Sollversion überholt, zeichnet PAM den Entzug neu auf. Bis zur Verifikation bleibt er verbleibende Exposition und wird
eskaliert. Schreibsperren und unbekannte Ausgänge bleiben unberührt. Wartet ein Entzug, weil das Ziel belegt ist, etwa
durch die offene Änderung eines anderen, ist er ebenfalls verbleibende Exposition; die BLF versucht ihn von selbst
weiter (`open-iam:SPEC-677` Nr. 9 e)). Dasselbe gilt, wenn die Verbindung zum Ziel nicht gesichert ist
(`TRANSPORT_NOT_SECURED`, dort f)): Ist noch nichts gesendet und kein früherer Aufruf ungeklärt, wartet der Auftrag ohne
Höchstzahl der Versuche und läuft nach der Behebung von selbst weiter; sonst gilt für ihn die allgemeine Regel, auch mit
`QUARANTINED`. PAM eskaliert ihn mit dem ersten Scheitern und nennt den Grund.

**Fehlende Ressource nach einem Wechsel:** Wurde eine Ressource von Hand gelöscht und danach die Konfiguration, der
Zugang oder die Adapterversion gewechselt oder eine Nachfolge freigegeben, belegt ihr Fehlen den Entzug in der BLF nicht
mehr; er bleibt offen und eskaliert. Je nach Fall gibt es einen Ausweg:

- **Rückkehr zum früheren Zugang,** wenn allein der Zugang gewechselt hat und die BLF die Ressource unter ihm schon
  gelesen hatte. Dann zählt ihr Fehlen wieder.
- **Abwesenheit bestätigen** durch zwei Personen (`open-iam:SPEC-675` Nr. 6), wenn die BLF `absenceUnconfirmed` zeigt.
  Für beide gilt „Fehlen im Ziel feststellen“; sie prüfen auch, ob die Ressource unter anderem Namen besteht. PAM ruft
  `confirmAbsence` jeweils unter der Identität der handelnden Person auf, nie unter einer technischen; `ABSENCE_CONFIRM`
  ist eine eigene Berechtigung. Ändert sich dazwischen der Sollzustand, die Freigabe oder der Zugang, beginnt es neu.
  Danach liest die BLF erneut; erst dieses Lesen schließt den Entzug ab. Angelegt wird dadurch nichts, auch wenn ein
  Bedarf besteht; dafür gilt „Abweichungen“. Taucht die Ressource später wieder auf, ohne dass PAM sie seither selbst
  neu angelegt hat, ist die Bestätigung widerlegt: Der Entzug gilt nicht mehr als bestätigt, und PAM führt den Zugriff
  wieder als verbleibende Exposition und eskaliert ihn. Besteht kein Bedarf mehr und gilt `DISABLE` oder `REMOVE`,
  erteilt PAM die Freigabe nach „Letzter Bedarf“ erneut, weil die frühere nicht auflebt; hatte eine Person den Entzug
  verworfen, stößt ihn nur eine Person neu an.
- **Verwerfen** mit `DISCARD` durch eine berechtigte Person (`open-iam:SPEC-677` Nr. 5). PAM lässt es nur zu, wenn kein
  Bedarf, auch kein Grundbedarf, und keine Schutzmaßnahme die Ressource mehr betrifft; eine Ausnahme nennt allein
  „Übernahme einer vorhandenen Ressource“, Nr. 5. PAM hält die Entscheidung zuerst je Ressource fest. Steht nach
  `onLastDemand` noch ein Löschen oder Deaktivieren aus, erklärt PAM unter der Identität derselben Person zuerst `KEEP`
  (`open-iam:SPEC-675` Nr. 2 c) (5)), weil `DISCARD` diese Behandlung nicht aufgibt; die Person braucht dafür neben
  `ORDER_DECISION` auch `RELEASE_REMOVAL`, und PAM prüft beides vorher. Danach verwirft PAM unter derselben Identität
  jeden Auftrag der Ressource, der noch einen Entzug trägt. Verwerfen lässt sich nur ein Auftrag in `QUARANTINED`;
  `KEEP` und der Wegfall des Grundbedarfs können einen neuen auslösen, der erst noch läuft. Gelingt er, ist bestätigt,
  was er entfernt hat; nach `KEEP` bleibt die Ressource selbst bestehen und damit verbleibende Exposition. Sonst
  verwirft PAM ihn, sobald er in `QUARANTINED` steht, auch nach einem Neustart, und prüft unmittelbar vorher, ob die
  Entscheidung noch gilt. Bis dahin nimmt PAM an dieser Ressource nichts mit `RESUME` wieder auf, und auch danach stößt
  es den Entzug nicht von selbst neu an. Die Entscheidung endet, sobald ein neuer Bedarf die Ressource verlangt, eine
  Schutzmaßnahme sie betrifft oder eine berechtigte Person den Entzug erneut anstößt. Sie endet auch, wenn die Person
  ihre Berechtigung verliert, bevor alles verworfen ist; PAM legt den Rest dann einer anderen berechtigten Person vor.
  Ein verworfener Entzug gilt in PAM nie als bestätigt. In der BLF ist er damit aufgegeben und hindert die Stilllegung
  ihrer Bindung nicht mehr, außer der Ausgang eines Aufrufs ist noch unbekannt. PAM führt den Zugriff deshalb selbst als
  verbleibende Exposition und eskaliert ihn, auch nach der Stilllegung. Das endet erst nach „Fehlen im Ziel
  feststellen“. Wer verworfen hat, darf eine der beiden Personen sein.

**Fehlen im Ziel feststellen:** Kann PAM einen Entzug nicht durch Lesen belegen, endet die verbleibende Exposition nur,
wenn zwei verschiedene Personen unabhängig voneinander und vom Adapter im Ziel festgestellt haben, dass der Zugang
fehlt. Beide brauchen eine eigene Berechtigung dafür. PAM hält jede Feststellung fest (`SPEC-039`) und zeigt der zweiten
Person die erste. Dieselbe Person auf beiden Seiten ist `FOUR_EYES_VIOLATION`, ebenso eine **begünstigte**: wer durch
einen gültigen oder beantragten Grant an der Ressource oder an dem Zugang, den die Exposition betrifft, begünstigt ist
oder durch einen beendeten, dessen Entzug dort nicht bestätigt ist, ebenso die Person einer offenen Sitzung oder
Übergabe. Begünstigt ein Grant einen technischen Dienst (Workload), begünstigt er an jeder Stelle dieser Spezifikation
auch die ihm zugeordneten Personen. Ein Grant oder Antrag begünstigt an jeder Ressource, jedem Konto und jeder Rolle,
die er selbst oder ein Teil seiner Abbildung nennt (`SPEC-088`). Dabei zählt, wer ihm jetzt zugeordnet ist oder es bei
einer festgehaltenen Übergabe war, deren Wert noch gelten kann, oder bei einer Zulassung, solange sie oder ihre Sitzung
offen ist. Die jetzige Zuordnung liest PAM bei jeder solchen Prüfung über die Anwendung (`SPEC-063`); für einen
Workload, den es nicht mehr gibt, ist sie leer. Was gilt, wenn sie nicht lesbar ist, sagt „Zuordnung nicht lesbar“. Sind
Grants durch einen Restore verloren, nennt der äußere Nachweis die Begünstigten; fehlt die Angabe, weist PAM darauf hin,
und beide Personen erklären ausdrücklich, nicht begünstigt zu sein. PAM prüft das bei jeder Feststellung und bei der
zweiten für beide. Solange ein Aufruf mit ungeklärtem Ausgang den Zugang noch herstellen kann, zählt keine Feststellung
des Fehlens; eine frühere wird danach neu getroffen. Wann das endet, hängt vom Weg ab:

- Bei einem Aufruf der BLF endet es, sobald die BLF ihn geklärt hat, nach „Mit Rest stilllegen“ (LH-FA-18.b), sobald
  `bindingRemainder` den Bereich nicht mehr als belegt nennt (`areaHeld`). **Grenze:** An einer Bindung in Betrieb kann
  ein Aufruf ohne Frist die Exposition auf Dauer offen halten; dann hilft nur die Stilllegung mit `lateEffectsExcluded`.
- Bei einem Vorgang des Wegs `PAM` endet es, sobald er geklärt ist oder zwei verschiedene, nicht begünstigte Personen
  unabhängig vom Adapter festgestellt haben, dass er im Ziel nicht mehr wirken kann (`SPEC-039`, `PROCESS_ENDED`). Sie
  brauchen dieselbe Berechtigung wie für die Feststellung des Fehlens, und die Regeln zu Begünstigten gelten ebenso. Das
  gilt auch nach einer Stilllegung oder Nachfolge.

Gilt `absenceUnconfirmed`, geht das Bestätigen in der BLF vor, soweit es möglich ist. Sonst endet mit der zweiten
Feststellung allein die Exposition in PAM; ein verworfener Entzug gilt auch danach nicht als bestätigt. Beobachtet PAM
den Zugang später wieder, ohne ihn selbst neu bereitgestellt zu haben, führt es ihn wieder als verbleibende Exposition.
Fehlen zwei Personen, die nicht begünstigt sind, bleibt sie bestehen.

**Zuordnung nicht lesbar:** Kann PAM die jetzige Zuordnung eines Workloads nicht lesen, der an der betroffenen
Ressource, Regel oder Bindung begünstigt ist, hängt es von der Handlung ab:

- **Sie kann Zugang ermöglichen:** PAM nimmt sie nicht an (`WORKLOAD_ASSIGNMENT_UNREADABLE`). Das sind das Freigeben
  einer Zugriffsvorgabe, einer Abbildung oder einer Herausgabe-, Sitzungs-, Notfall- oder Wechselregel, eines Ersatzes
  und einer Übernahme, das Genehmigen eines Antrags (Umfang nach LH-FA-03.a, „Personen“), das Freigeben und Zurückziehen
  eines Überprüfungsplans, das Bestätigen einer Überprüfung außer der einer Bindung, das Aufheben einer Zugangssperre,
  das Bestätigen einer geänderten Kennung als dieselbe Ressource (LH-FA-01.a), das Bestätigen eines Grants oder eines
  anderen Belegs nach einem Restore (LH-FA-17.a), `RESET_VALUE` und `RECREATE`, das Fortsetzen eines erweiternden oder
  neutralen Auftrags (LH-FA-16.a) und das Anzeigen einer verlorenen oder erwarteten Kennung. Ebenso lehnt PAM den
  Abbruch eines Credential-Wechsels und das Zurückziehen einer Wechselregel ab (LH-FA-07.a), weil ein bekannter Wert
  dadurch länger gelten kann.
- **Jede andere,** für die Begünstigte ausgeschlossen sind: Es zählen die an Übergaben und Zulassungen festgehaltenen
  Zuordnungen. PAM weist auf die fehlende Angabe hin, und jede handelnde Person erklärt ausdrücklich, nicht begünstigt
  zu sein. PAM hält die Erklärung an der Handlung und im Audit fest. Die Zahl der Personen bleibt gleich. So laufen
  Vergleich, Stilllegung und Feststellungen auch ohne die Quelle weiter.

**Grenze:** Eine falsche Erklärung erkennt PAM in diesem Moment nicht. Hängt ein Entzug an einer Handlung der ersten
Gruppe, etwa an der Freigabe einer passenden Wechselregel oder am Wiedereintragen einer verlorenen Kennung, wartet er,
bis die Zuordnung lesbar ist; bis dahin bleibt er eskalierte Exposition. Auch eine Nachfolge kann warten, wenn sich ein
Credential-Wechsel vor dem ersten `change` nicht abbrechen lässt.

**Eingetretene Schutzwirkung feststellen:** Ist an einer stillgelegten Bindung eine Schutzwirkung nicht bestätigt
(LH-FA-18.b, „Mit Rest stilllegen“ Nr. 2 und „Neuaufbau“, Schritt 3), endet diese Exposition auch, wenn zwei Personen
unabhängig voneinander und vom Adapter festgestellt haben, dass die Wirkung im Ziel eingetreten ist, etwa der frühere
Ablauf gesetzt oder das Konto deaktiviert (`SPEC-039`, `EFFECT_CONFIRMED`). Berechtigung, Ausschluss der Begünstigten
und die Regel zu ungeklärten Aufrufen gelten wie für das Fehlen. Jede andere Exposition an derselben Ressource bleibt
bestehen. Beobachtet PAM später, dass die Wirkung fehlt, ohne sie mit einer neuen Freigabe selbst geändert zu haben,
besteht die Exposition wieder.

Verlangt ein Grundbedarf die Ressource noch, bleibt nur das Bestätigen, weil er das Verwerfen ausschließt; allein beim
Neuaufbau lässt PAM ihn dafür entfallen (LH-FA-18.b). Ein Bestätigen ist nicht möglich, solange die Bindung nicht
`ACTIVE` ist oder nach einem Restore wartet, ein Aufruf offen ist, ein Auftrag der Ressource in `IN_PROGRESS` oder
`RECONCILING` steht, eine Übernahme offen ist oder ein Umbenennungsbefund besteht. PAM prüft das vor jeder der beiden
Feststellungen und nennt der Person das Hindernis. Über andere Aufträge in `QUARANTINED` entscheidet eine berechtigte
Person.

**Letzter Bedarf:** Entfällt der letzte Bedarf einer Ressource, gelten ihre bestätigten Inhalte in der BLF weiter als
verlangt (`open-iam:SPEC-677` Nr. 7 a)). PAM lässt den Zugang deshalb nie allein durch diesen Wegfall enden:

- **Anwesenheit gibt keinen Zugang** (`presenceGrants = false`): PAM führt je Ressource einen eigenen **Grundbedarf**,
  der nur ihre Anwesenheit verlangt. Endet der letzte Grant, enthält der Sollzustand weder Mitglieder noch Werte, die
  Zugang geben, und die BLF entzieht sie. Die Klasse trägt `onLastDemand = RETAIN`. Für Begrenzungsfelder nennt der
  Grundbedarf den letzten Wert, aber nur, solange kein Grant die Ressource nutzt.
- **Anwesenheit gibt Zugang** (`presenceGrants = true`): Einen Grundbedarf gibt es nicht. Die Klasse trägt `onLastDemand
  = REMOVE` mit freigegebenem `DELETE` oder `DISABLE` mit freigegebenem `DISABLE`, sonst gibt PAM die Bindung nicht frei
  (`CAPABILITY_NOT_DECLARED`). Wer die Bindung freigibt, autorisiert damit diese Behandlung. Unmittelbar nach dem
  Wegfall des letzten Bedarfs erteilt PAM bei `REMOVE` die Löschfreigabe über `releaseRemoval` mit `RELEASE` und ohne
  Bedarfe; sie wirkt nachträglich (`open-iam:SPEC-675` Nr. 2 c)). Ist inzwischen ein neuer Bedarf entstanden, weist die
  BLF sie ab, und nichts wird gelöscht. PAM wiederholt sie, solange die Behandlung aussteht und keine Freigabe besteht,
  auch nach einem Neustart, nach einem Auftrag, der ohne Entscheidung einer Person verworfen wurde, ebenso bei
  `DISABLE`. Hat eine Person den Entzug nach „Wiederaufnahme von Entzügen“ verworfen oder die Löschfreigabe nach einem
  Restore beendet, erteilt PAM sie nicht mehr von selbst, sondern erst, wenn eine berechtigte Person den Entzug erneut
  anstößt oder ein neuer Bedarf entstanden und wieder entfallen ist. Hat die Ressource keinen Eigentumsnachweis, etwa
  nach dem Aufgeben einer Zuordnung, erteilt PAM keine Löschfreigabe. Mit der Aufnahme jeder Übernahme endet eine
  geltende, auch wenn die Übernahme später scheitert (`open-iam:SPEC-675` Nr. 5 d)); solange sie läuft, weist die BLF
  eine neue ab. Nach deren Ende erteilt PAM sie wie sonst, wenn kein Bedarf mehr besteht, auch wenn der letzte schon
  während der Übernahme entfallen ist. `KEEP` verwendet PAM allein, wenn eine Person den Entzug verwirft oder nach einem
  Restore eine alte Löschfreigabe beendet; eine spätere Löschfreigabe ersetzt es.

Ein Zugang gilt erst als entzogen, wenn sein Fehlen oder die Deaktivierung der Ressource im Ziel nachgelesen ist. Dass
die BLF eine Ressource nicht mehr führt, belegt das nicht (`open-iam:SPEC-679` Nr. 4 f)). Eine verwaiste Ressource ohne
diesen Beleg ist verbleibende Exposition.

**Übernahme einer vorhandenen Ressource:** Eine Ressource, die PAM nicht angelegt hat, etwa ein vom Betreiber angelegtes
Konto, ist fremd: PAM meldet sie und lässt sie unverändert (LH-FA-13), auch wenn eine Vorgabe sie nennt. Unter
Verwaltung kommt sie allein durch eine Übernahme, je Ressource einzeln und durch zwei Personen (`open-iam:SPEC-675` Nr.
5 c) und d)). Ein übereinstimmender Name genügt nie; maßgeblich ist die stabile Kennung im Ziel.

1. **Voraussetzungen.** Die Bindung ist `ACTIVE` und trägt keine Freigabesperre. An der Ressource ist keine andere
   Übernahme offen, kein anderer Auftrag läuft, und der Ausgang keines Aufrufs außerhalb dieser Übernahme ist ungeklärt.
   Ein lebender Bedarf verlangt die Ressource, und die BLF zeigt für sie kein `previousFoundElsewhere`. Der Adapter
   liefert eine Vorschauabfrage, und die Übernahme ist für die Klasse nachgewiesen; eine Klasse in `unguardedClasses`
   ist ausgeschlossen, ebenso eine Übernahme, die eine Operation aus `unprovenOperations` braucht. Für das Anlegen
   braucht es keinen Nachweis. Fehlt etwas davon, nimmt PAM keinen Antrag an.
2. **Andere offene Aufträge.** Von Hand zu verwerfen ist vorher nichts: Mit der Aufnahme der Übernahme beendet die BLF
   jeden anderen wartenden Auftrag der Ressource (`ORDER_SUPERSEDED`). Kein Entzug geht dabei verloren; der
   einschränkende Auftrag der Übernahme trägt jeden geschuldeten, auch den einer Schutzmaßnahme (`open-iam:SPEC-675` Nr.
   5 d) (2)). Deckt die Freigabe einen davon nicht, kommt die Übernahme nicht zustande, und die alten Aufträge bleiben.
   Zwei Fälle trägt der Auftrag nicht: Ein Löschen oder Deaktivieren, das eine Löschfreigabe verlangt, endet mit dieser
   („Letzter Bedarf“). Ein Entzug, den die BLF zurückhält (`open-iam:SPEC-676` Nr. 1 e)), bleibt geschuldet; die
   Vorschau zeigt ihn als „nicht enthalten“.
3. **Vorschau.** PAM liest die Ressource unmittelbar vorher über die Vorschauabfrage und stellt sie dem Sollzustand
   gegenüber. Es zeigt die Kennung, jeden Wert und jedes Mitglied, das hinzukommt, sich ändert oder entfällt, ob die
   Ressource aktiviert oder deaktiviert wird, jeden noch geschuldeten Entzug, eine ausstehende Behandlung und was nach
   dem Ende des letzten Bedarfs mit ihr geschieht, also auch ein späteres Löschen oder Deaktivieren. Bei Mitgliedern
   zeigt es die vollständige Zielmenge und nennt gesondert, welche schon vorhanden sind und **bleiben**; ebenso jeden
   Feldwert, der bleibt, bei zusammengeführten Feldern je Eintrag. Bei einem geheimen Feld zeigt es nur, ob die
   Übernahme es schreibt. Es sagt außerdem, dass Entzüge zuerst wirken und nach einem Abbruch bestehen bleiben und dass
   eine geltende Löschfreigabe endet. Einen Bedarf, der die Abwesenheit einer Ressource verlangt, bildet PAM nicht. Hält
   eine Schutzmaßnahme Erweiterungen an der Ressource an (`open-iam:SPEC-676` Nr. 3), umfasst die Übernahme allein die
   Entzüge und das Kennzeichen; die Vorschau zeigt das Übrige trotzdem und kennzeichnet es als „folgt später“, weil es
   erst nach deren Ende auf dem gewöhnlichen Weg kommt. Übernommen wird immer der ganze Umfang der Klasse, damit kein
   bisheriges Recht unbemerkt bestehen bleibt. Trägt ein Begrenzungsfeld einen Wert, den keine gültige Freigabe
   verlangt, nimmt PAM keinen Antrag an, bis ein Bedarf ihn verlangt oder der Betreiber ihn im Ziel entfernt.
4. **Stellen und freigeben.** Eine berechtigte Person stellt den Übernahmeantrag (`SPEC-037`) mit genau dieser Vorschau.
   Eine andere bekommt dieselbe Vorschau und gibt genau diese Ressource frei oder lehnt ab. Wer „Person“ ist, regelt
   „Freigabeantrag“; dieselbe Person auf beiden Seiten ist `FOUR_EYES_VIOLATION`. Ebenso ist von der Freigabe
   ausgeschlossen, wer an dieser Ressource begünstigt ist („Fehlen im Ziel feststellen“), auch durch einen beendeten
   Grant mit nicht bestätigtem Entzug oder eine offene Sitzung oder Übergabe; stellen darf diese Person.
5. **Ausführen.** Vor jedem Aufruf von `adopt` prüft PAM die Voraussetzungen aus 1 und die Berechtigung beider Personen,
   auch dass die freigebende nicht begünstigt ist, und, solange PAM keinen Auftrag angenommen hat, auch die Vorschau
   durch erneutes Lesen. Weicht etwas ab, auch Kennung, Unterschiede, Sollversion oder Revisionsstand der Bindung, ruft
   PAM nicht auf; besteht noch kein Auftrag, ist der Antrag hinfällig (`APPROVAL_REQUEST_STALE`); allein bei einem
   anderen laufenden Auftrag oder einem ungeklärten Ausgang wartet PAM wie unter „Kein Auftrag entstanden“. Sonst ruft
   PAM `adopt` unter der Identität der freigebenden Person auf, mit der Kennung aus dem Antrag und `requestId` als
   `commandId`. Solange die Übernahme läuft, antwortet die BLF mit `WRITE_LOCKED`.
   - **Kein anderer Weg:** PAM bietet `adopt` nur so an.
     - **Zugehörigkeit:** Ob ein Auftrag zu einer Übernahme gehört, sagt die BLF in `adoption` (`open-iam:SPEC-674` Nr.
       3); PAM speichert die Angabe zu jedem Auftrag unverändert, auch nach dem Ende der Übernahme. Zum Antrag gehören
       allein die Aufträge mit `adoption`, die PAM bei der Aufnahme dieser Übernahme oder danach als deren weitere
       angenommen hat; PAM hält den Bezug in derselben Transaktion fest. Einen Auftrag mit `adoption`, zu dem kein
       Antrag in `EXECUTING` besteht, weist PAM ab. Jeden anderen Auftrag der Ressource prüft es nach den gewöhnlichen
       Regeln, auch während der Übernahme und bei gleicher Sollversion; sein Ende berührt den Antrag nicht, außer es
       beendet in der BLF die Übernahme.
     - **Annahme:** Der `OrderStore` von PAM nimmt zu einem Antrag nur Aufträge zu dessen Sollversion an, höchstens
       einen offenen je Art (`open-iam:SPEC-677` Nr. 1), nur in `EXECUTING`, nur mit unveränderter `restoreId` und nur,
       wenn die Freigabe jede Operation deckt: Ein Mitglied hinzuzufügen deckt sie, wenn es zur gezeigten Zielmenge
       gehört, eines zu entfernen, wenn sie es als entfallend oder als geschuldeten Entzug ausweist, ein Feld zu
       schreiben, wenn sie die Änderung auf diesen Wert ausweist oder ihn als bleibend zeigte, die Ressource zu
       aktivieren, wenn sie das ausweist, und sie zu deaktivieren, wenn sie das selbst oder als geschuldeten Entzug
       ausweist. Bei einem Feld, das mehrere Einträge zusammenführt (`UNION`), prüft PAM je Eintrag wie bei Mitgliedern,
       denn die BLF schreibt dort auch Zwischenstände (`open-iam:SPEC-677` Nr. 1 f)): Jeder hinzukommende Eintrag gehört
       zum gezeigten Zielwert, jeder entfallende ist als entfallend oder geschuldet ausgewiesen, und ein anderer darf im
       geschriebenen Wert stehen bleiben, wenn die Vorschauabfrage ihn unmittelbar vorher im Ziel zeigt. Ist er dabei
       nicht lesbar (`UNREADABLE`), nimmt PAM den Auftrag nicht an. Bei einem geheimen Feld entfällt die Prüfung je
       Eintrag; dort deckt die Freigabe allein, was `fieldChanges` nennt. Unter angehaltenen Erweiterungen nach 3 deckt
       sie allein Entzüge und das Kennzeichen. PAM prüft jeden Auftrag einzeln; keiner muss die ganze Freigabe
       enthalten. Ein neutraler Auftrag ohne Operation ist zulässig, wenn nichts zu ändern ist.
     - **Weitere Aufträge:** Ändert jemand das Ziel vor dem Abschluss von Hand, darf ein weiterer Auftrag derselben Art
       folgen, sobald der vorige beendet ist (`open-iam:SPEC-675` Nr. 5 d) (4)): Er entfernt einen wieder aufgetauchten
       Inhalt erneut oder stellt ein Mitglied oder einen Feldwert wieder her, den beide Personen als bleibend oder
       hinzukommend gesehen haben. Mit demselben Inhalt folgen höchstens zwei weitere; die Aufträge vom Beginn der
       Übernahme zählen nicht mit. Verlangt ein Lesen ihn danach noch einmal, legt die BLF keinen mehr an, und der
       lesende Auftrag steht mit `DRIFT_DETECTED` in `QUARANTINED`.
     - **Fremder Inhalt:** Einen Inhalt, den jemand währenddessen von Hand hinzufügt und den die Vorschau nicht nannte,
       entfernt die Übernahme nicht, und er hält sie nicht auf. PAM führt ihn sofort als unbekannte Exposition; nach dem
       Abschluss legt ihn die nächste Bestandsaufnahme vor, und es gilt „Abweichungen“. Verbietet ihn eine
       Schutzmaßnahme, meldet die BLF ihn als `PROTECTIVE_MEASURE_BLOCKED` und entzieht ihn mit einem eigenen Auftrag
       ohne `adoption`: an einer eigenen Ressource im schon verwalteten Umfang, sobald kein anderer Entzug offen ist,
       sonst mit dem Abschluss. Eine neue Freigabe der Übernahme braucht das nicht. Scheitert die Übernahme einer
       fremden Ressource, bleibt er bestehen und eskaliert.
     - **Reihenfolge:** Entfernen und Hinzufügen sind verschiedene Arten, denn PAM setzt `RestoreHold` nicht um; der
       einschränkende Auftrag läuft zuerst. Ist einer davon verworfen oder ist `refusedAt` gesetzt (`SPEC-037`), nimmt
       PAM zu diesem Antrag keinen weiteren an.
     - **`ReleaseCheck`:** Vom ersten angenommenen Auftrag eines Antrags bis zum Ende seiner Übernahme antwortet
       `ReleaseCheck` für diese Ressource und die Sollversion des Antrags nur `RELEASED`, solange der Antrag in
       `EXECUTING` steht, keiner seiner Aufträge verworfen und `refusedAt` leer ist, Sollversion, Revisionsstand der
       Bindung und `restoreId` die des Antrags sind, beide Personen noch berechtigt sind und für die Bindung kein
       Freigabeantrag in `EXECUTING` steht; bei neuerer Sollversion antwortet er `SUPERSEDED`, sonst `WITHDRAWN`. Davor,
       danach und für einen Auftrag mit neuerer Sollversion gilt die gewöhnliche Regel. `ReleaseCheck` erfährt den
       Auftrag nicht; `WITHDRAWN` beendet deshalb auch einen Entzug neben der Übernahme und mit ihm die Übernahme. Die
       BLF leitet dann mit neuer Sollversion neu ab. Für sie antwortet PAM nach der gewöhnlichen Regel `RELEASED`,
       solange die Schutzmaßnahme und die übrigen Freigaben gelten, und der Entzug beginnt neu.
   - **Ausgang** (`open-iam:SPEC-675` Nr. 5 d) (5) und (6)): Maßgeblich sind die Aufträge, nicht die Antwort des
     Aufrufs. Gelungen ist die Übernahme, wenn alle ihre Aufträge verifiziert sind und `resource` den Eigentumsnachweis
     `ADOPTED` nennt. Ein wartender oder ein Auftrag in `QUARANTINED` hält sie offen. Wird einer verworfen oder ändert
     sich die Sollversion, ist sie gescheitert: Kein anderer sendet mehr, und die BLF beendet alle. Hat PAM einen
     weiteren Auftrag abgewiesen (`refusedAt`), sendet ebenfalls keiner mehr; der lesende steht in `QUARANTINED`, und
     die Übernahme endet, wenn eine berechtigte Person ihn verwirft. PAM zeigt jeden noch offenen Auftrag mit seinem
     Grund an und legt den in `QUARANTINED` zur Entscheidung vor. Ist der Adapter nicht zugelassen oder nicht
     eingebunden, warten die Aufträge, bis er es wieder ist oder eine neue Sollversion die Übernahme beendet.
   - **Nach dem Scheitern** bleibt ein ausgeführter Entzug bestehen; PAM stellt das Entzogene nicht wieder her. War die
     Ressource vorher fremd, bleibt sie es, auch wenn sie das eigene Kennzeichen schon trägt; war sie eine eigene,
     bleibt sie das. Was allein wegen der Freigabe entfallen sollte und noch besteht, entfernt die BLF nicht mehr; PAM
     führt es als unbekannte Exposition. Ein Aufruf mit ungeklärtem Ausgang sperrt die Ressource, bis die BLF ihn durch
     Lesen klärt; bis dahin zählt seine mögliche Wirkung als verbleibende Exposition. Noch geschuldete Entzüge leitet
     die BLF neu ab; an einer fremden Ressource führt sie sie nicht aus, und PAM eskaliert sie als verbleibende
     Exposition. Eine neue Übernahme verlangt neue Vorschau, neuen Antrag und neue Freigabe.
   - **Kein Auftrag entstanden:** Antwortet die BLF mit `WRITE_LOCKED`, ohne dass PAM zu diesem Antrag einen Auftrag
     angenommen hat, läuft noch ein anderer Auftrag oder der Ausgang eines Aufrufs ist ungeklärt. PAM nennt das
     Hindernis, wartet und ruft nach erneuter Prüfung wieder auf; solange der Antrag in `EXECUTING` steht, nimmt es an
     einer fremden Ressource keinen anderen Auftrag mit `RESUME` wieder auf, weil er dort ohnehin nichts ausführt. An
     einer eigenen laufen Entzüge weiter und gehen der Übernahme vor. Solange PAM keinen Auftrag angenommen hat, kann
     jede Person den Antrag zurückziehen, die Übernahmen stellen oder freigeben darf. Bei jeder anderen Abweisung ohne
     angenommenen Auftrag ist er hinfällig. So ist der Ausgang auch klar, wenn die freigebende Person ihr Recht
     inzwischen verloren hat.
   - **Sperre während der Ausführung:** Eine Freigabesperre, die erst jetzt entsteht, hält wie sonst nur Erweiterungen
     an. Ein Entzug, der den Sollzustand ändert, beendet die laufende Übernahme; der Antrag ist gescheitert, sobald ihre
     Aufträge beendet sind.
   - **Auftrag in `QUARANTINED`:** PAM nimmt ihn nie von selbst wieder auf. Eine berechtigte Person setzt ihn mit
     `RESUME` fort, solange der Antrag gilt, oder verwirft ihn. Auch das ist keine Entscheidung nach „Wiederaufnahme von
     Entzügen“; geschuldete Entzüge bleiben geschuldet.
6. **Danach** gilt die Ressource als verwaltet wie eine selbst angelegte. Das bisherige Passwort bleibt gültig. Bis es
   gewechselt ist (LH-FA-07.a, Anlass `TAKEOVER`), kann sich anmelden, wer es kennt; PAM führt das als verbleibende
   Exposition.

**Ersetzte Ressource:** Wurde eine verwaltete Ressource im Ziel gelöscht und unter demselben Namen neu angelegt, zeigt
die BLF das mit `identityChanged`. Sie schreibt dann an keiner von beiden, auch keine Sperre und keinen Entzug
(`open-iam:SPEC-675` Nr. 4 e)). PAM behandelt jeden betroffenen Zugriff als verbleibende Exposition und eskaliert ihn.
Der Weg zurück verlangt zwei Personen:

1. Die erste stellt nach einem vollständigen Bestandslauf im Ziel fest, dass die bisherige Ressource nicht unter anderem
   Namen fortbesteht. Findet die Person sie oder zeigt die BLF `previousFoundElsewhere`, wird sie vorher im Ziel
   gelöscht, oder PAM übernimmt sie unter ihrem neuen Namen als eigene Ressource und verlangt offene Entzüge auch dort.
   Danach folgt ein weiterer Bestandslauf; solange `previousFoundElsewhere` besteht, weist die BLF das Aufgeben ab.
2. Dieselbe Person gibt die alte Zuordnung mit `releaseOwnership` auf. Die Kennung der neuen Ressource entnimmt PAM der
   Vorschauabfrage; als Grund übergibt es allein einen Code. Solange ein Aufruf, ein laufender Auftrag oder eine
   Übernahme der Ressource offen ist, weist die BLF das ab. PAM hält Person, Feststellung und Zeitpunkt fest. Diese
   Feststellung beendet keine Exposition; dafür gilt die Übernahme oder „Fehlen im Ziel feststellen“. Im Ziel ändert das
   nichts; die neue Ressource ist jetzt fremd.
3. Die Übernahme folgt wie oben. Wer die Zuordnung aufgegeben hat, darf den Antrag stellen, aber nicht freigeben. Die
   Vorschau weist auch jeden noch geschuldeten Entzug aus. Erst nach der Übernahme wirken Sperren und Entzüge wieder.

Hat PAM die Ressource selbst löschen lassen und erscheint danach eine gleichnamige, zeigt die BLF kein
`identityChanged`: Die neue ist in der Regel fremd, und ohne Aufgeben gilt der gewöhnliche Weg der Übernahme
(`open-iam:SPEC-675` Nr. 4 a)).

Verlangt kein Bedarf mehr die Ressource, übernimmt PAM die neue nicht; ein noch offener Entzug folgt „Wiederaufnahme von
Entzügen“.

**Verlorene Kennung:** Vergibt ein Ziel keine eigene Kennung, trägt sie ein Wert, den die Anlage in ein lesbares Feld
geschrieben hat. Leert oder ändert ihn jemand, zeigt die BLF `identityUnproven` und schreibt an der Ressource nicht
mehr, auch keinen Entzug (`open-iam:SPEC-675` Nr. 4 f)). PAM behandelt jeden betroffenen Zugriff als verbleibende
Exposition und eskaliert ihn. Aufgeben der Zuordnung und Übernahme sind für eine solche Klasse nicht möglich. Es bleiben
zwei Wege:

- **Wert wieder eintragen.** Eine Person mit der Berechtigung `IDENTITY_DISCLOSE` lässt sich den erwarteten Wert über
  `expectedIdentity` anzeigen; als Grund übergibt PAM allein einen Code. Wer nach „Fehlen im Ziel feststellen“ an dieser
  Ressource begünstigt ist, bekommt den Wert nicht: Er könnte ihn an einem anderen Objekt eintragen, das PAM dann als
  die verwaltete Ressource behandelt. PAM prüft das vor dem Aufruf und weist mit `ACCESS_DENIED` ab, weil die BLF eine
  Begünstigung nicht kennt. Fehlt nach einem Restore die Angabe der Begünstigten, erklärt die Person vorher
  ausdrücklich, nicht begünstigt zu sein, und PAM hält die Erklärung im Audit fest. Ohne bestimmbare Person zeigt PAM
  den Wert nicht. Die Person prüft im Ziel, dass es noch dasselbe Objekt ist, und trägt den Wert dort zeichengleich ein.
  PAM zeigt ihn nur ihr, speichert ihn nicht und nennt ihn in keinem Audit-Ereignis, Fehler, Log, Trace und Metrikwert.
  Ob die Ressource wieder eine eigene ist, entscheidet allein das nächste Lesen; danach laufen wartende Entzüge nach
  „Wiederaufnahme von Entzügen“ weiter, aber auch Erweiterungen und ein freigegebenes Löschen. War das Objekt
  zwischendurch abwesend oder zeigt ein Bestandslauf es unter anderem Namen, weist die BLF die Anzeige ab, weil es ein
  anderes sein kann.
- **Im Ziel entfernen.** Vorher stellt eine Person nach einem vollständigen Bestandslauf im Ziel fest, ob das bisherige
  Objekt unter anderem Namen besteht. Findet sie es oder zeigt die BLF `previousFoundElsewhere`, löscht der Betreiber
  auch dieses. Die verbleibende Exposition endet hier nicht schon mit dem nachgelesenen Fehlen unter dem bisherigen
  Namen, sondern erst nach „Fehlen im Ziel feststellen“; beide Personen prüfen dabei auch andere Namen.

Den Entzug für den gelesenen Stand zu bestätigen (`confirmRemoval`, `open-iam:SPEC-675` Nr. 4 g)) bietet PAM nicht an:
Die BLF lässt es bei einer Bindung mit `coordinationRef` nicht zu, und jede Bindung von PAM trägt eine (`SPEC-006`).

**Grenze:** Dass die bisherige Ressource nur umbenannt wurde, kann unbemerkt bleiben; dann besteht ihr Zugang fort.
Scheitert die Übernahme einer fremden Ressource nach einem Teil ihrer Änderungen, führt PAM das Geschriebene, soweit es
Zugang gibt, als verbleibende Exposition. Es endet mit einer neuen Übernahme oder, wenn kein Bedarf mehr besteht, wenn
der Betreiber es im Ziel entfernt hat und „Fehlen im Ziel feststellen“ erfüllt ist. Ein Ziel, das Konten allein am Namen
unterscheidet und Namen neu vergibt, lässt keine Übernahme zu.

**Restore:** Der Betreiber gibt jeden Restore bei der Initialisierung an (`RestoreNotice`, `open-iam:SPEC-428`). Die BLF
hält dann erweiternde Aufträge zurück; einschränkende laufen (`open-iam:SPEC-680`), sobald die Zugänge wieder zugeordnet
sind (Nr. 1). PAM setzt `RESTORE_UNVERIFIED` an jeder Bindung und beginnt auf dem Weg `PAM` nichts außer Entzügen.

**Welche Mandanten:** Die BLF nennt PAM die wiederhergestellten Mandanten (`restoredTenants` in `applyRestore`,
`open-iam:SPEC-428` Nr. 1); PAM leitet die Menge nicht selbst ab. Allein bei ihnen macht PAM Anträge hinfällig, beendet
oder verwirft etwas, kennzeichnet Bindungen und gleicht nach Nr. 2 bis 4 ab. Sperren setzt es in jedem Mandanten, je
`restoreId` einmal; eine beendete entsteht mit derselben Angabe nicht erneut. Ein Mandant, der erst nach dem Restore
angelegt ist, führt keinen Stand aus der Sicherung. Dort gibt es nichts abzugleichen, und jede Bindung gilt als belegt;
es bleibt die Freigabe der Restore-Sperre. Dafür genügt eine Person mit der Berechtigung `RESTORE_RELEASE`, weil dort
niemand etwas abgeglichen hat, das eine andere bestätigen müsste. PAM beendet dann `RESTORE_UNVERIFIED` an jeder Bindung
des Mandanten und gibt die Restore-Sperre der BLF frei wie in Nr. 5.

1. **Zuerst die Adapter.** Die Adapterquelle wird nicht mit der Datenhaltung zurückgesetzt; ihre Freigaben und Sperren
   gelten deshalb nach dem Restore unverändert. Ist sie doch zurückgesetzt oder ist das unklar, gibt der Betreiber sie
   erst wieder zum Lesen frei, wenn eine berechtigte Person sie gegen andere Nachweise abgeglichen und eine andere das
   bestätigt hat; bis dahin gilt sie als nicht lesbar. Der Betreiber bindet keine ältere Version eines Adapters ein, als
   zuvor lief (`open-iam:SPEC-675` Nr. 3 c)).

   **Angabe des Restores.** Der Betreiber gibt den Restore beim ersten Start an und übergibt dabei möglichst alle
   vorhandenen Nachweise `PTC-CT-08`. Er entfernt die Angabe, sobald jede Instanz `READY` ist und kein Prüfpunkt des
   Audits mehr aussteht (`open-iam:SPEC-428` Nr. 6). Auf die Freigabe der Restore-Sperre wartet er nicht: Jeder Start
   mit der Angabe setzt in seither angelegten Mandanten einmal die Sperren und signiert einen gelöschten Prüfpunkt
   dieses Restores erneut. Fehlte ein Nachweis, startet er mit der unveränderten Angabe des letzten Restores und dem
   Nachweis noch einmal, auch nach Starts ohne sie, und entfernt sie danach wieder. Vorher prüft er die Audit-Kette mit
   der letzten bekannten Nummer, weil der Start einen gelöschten Prüfpunkt verdeckt. Der erneute Start ergänzt die
   festgehaltenen Stände, solange die Restore-Sperre des Mandanten für PAM nicht freigegeben ist (`open-iam:SPEC-675`
   Nr. 3 b)); der laufende Abgleich und schon beendete Sperren bleiben bestehen.

   **Erst vergleichen, dann Zugänge zuordnen.** Das gilt für jede Bindung mit BLF-Anteil in einem wiederhergestellten
   Mandanten, die der wiederhergestellte Stand als nicht stillgelegt führt. Nach einem Restore gilt in der BLF keine
   Zuordnung von Zugangsdaten, bis die Anwendung sie wieder übergibt (`open-iam:SPEC-357` Nr. 3); so lange ruft sie das
   Ziel nicht auf.
   - **Zurückhalten:** Schon vor dem ersten Start mit der Angabe nimmt der Betreiber allein die Zuordnungen
     `DOMAIN_TARGET` der Fachdomäne `pam` für diese Bindungen aus der Liste, die die Anwendung übergibt, auch bei Starts
     dazwischen. Weiß er vorher nicht, welche das sind, hält er alle der Fachdomäne `pam` zurück und nimmt die übrigen
     nach dem Start sofort wieder auf. Zuordnungen anderer Fachdomänen bleiben darin, damit deren Entzüge laufen.
   - **Vergleichen:** Eine berechtigte, nicht begünstigte Person vergleicht je Bindung die Stände im Logeintrag der BLF
     mit der Aufzeichnung außerhalb des Restore-Bereichs. Diese nennt je Freigabe Bindung, bei einer Nachfolge auch die
     abgelöste und ob sich Klassennamen oder Schlüssel geändert haben, Adapterkennung, Adapterversion, `configDigest`
     und Zeitpunkt, dazu Beginn, Ende und `restoreId` jedes `hiddenObjectsPossible` (`SPEC-006`). Reicht sie nicht bis
     zur Sicherung zurück, gilt sie als fehlend. Ein Stand ist hier das Paar aus Adapterkennung und `configDigest`; eine
     andere Adapterversion allein ist kein anderer. Zu vergleichen sind allein der Stand, den die Sicherung als
     freigegeben führt, jeder danach für diese Bindung oder für eine, die sie unmittelbar oder über mehrere Nachfolgen
     abgelöst hat, freigegebene und jeder aus einem früheren Restore, der noch offen war. Hat eine dieser Nachfolgen
     Klassennamen oder Schlüssel geändert, muss der Logeintrag das Kennzeichen als unbestimmt nennen; sonst fehlt der
     Nachweis dieser Ablösung, und es gilt dasselbe wie bei einem fehlenden Stand, auch wenn jedes Paar genannt ist.
     Ältere nennt der Logeintrag nicht; sie sind durch den Nachweis bei ihrer Ablösung gedeckt. „Begünstigt“ gilt wie
     unter „Fehlen im Ziel feststellen“, bezogen auf jede Ressource der Bindung. PAM hält den Vergleich fest
     (`SPEC-052`) und setzt mit ihm, gleich mit welchem Ergebnis, ein verlorenes `hiddenObjectsPossible` wieder, das
     nach der Aufzeichnung noch stand, auch von einer verlorenen Nachfolge an der wieder geltenden Bindung; dann nimmt
     der Betreiber die Zuordnung der Bindung wieder auf.
   - **Fehlt ein Stand,** liefert der Betreiber zuerst den Nachweis wie oben nach, und die Person vergleicht erneut.
   - **Gibt es keinen Nachweis oder keine Aufzeichnung,** hält die Person das fest, und der Betreiber ordnet trotzdem
     zu, damit die Entzüge laufen. PAM setzt an der Bindung `hiddenObjectsPossible` (`SPEC-006`). Solange es steht,
     führt PAM jeden Entzug der BLF dort als verbleibende Exposition, auch wenn die BLF ihn bestätigt, bis „Fehlen im
     Ziel feststellen“ erfüllt ist.
   - **Ist das Kennzeichen der BLF unbestimmt,** hält die Person das fest, und es wird sofort zugeordnet: Die Bindung
     wartet ohnehin (Nr. 4), und kein Entzug gilt vorher als bestätigt.
   - **Grund:** Entzüge laufen trotz der Restore-Sperre. Fehlt ein Stand, kann einer als bestätigt gelten, obwohl das
     Ziel noch ein Objekt trägt, das der geltende Stand nicht findet. Ein später gelieferter Nachweis öffnet ihn nicht
     wieder, und der Bericht der Initialisierung zeigt den fehlenden Stand nicht.
   - **Bis zur Zuordnung** warten auch die Entzüge der BLF an dieser Bindung; PAM führt sie als verbleibende Exposition
     und eskaliert sie.
   - **Zu früh zugeordnet:** Verhindern kann PAM das nicht. Sieht es an einer solchen Bindung ohne festgehaltenen
     Vergleich eine Zugangskennung (`accessId`), meldet es das, und der Betreiber entfernt die Zuordnung über
     `removedBindingIds` (`open-iam:SPEC-357` Nr. 2), bis verglichen ist; lässt er sie nur weg, weist die BLF die ganze
     Liste ab. Zeigt ein Vergleich einen fehlenden Stand oder eine Nachfolge ohne Nachweis, setzt er
     `hiddenObjectsPossible` wieder oder fehlt die Aufzeichnung, führt PAM jeden Entzug der BLF an dieser Bindung, der
     seit dem ersten Start mit der Angabe dieses Restores bestätigt wurde, wieder als verbleibende Exposition, bis
     „Fehlen im Ziel feststellen“ erfüllt ist. Wann zugeordnet wurde, kennt PAM nicht. Kein späterer Vergleich beendet
     eine solche Exposition; er gilt nur für Entzüge, die danach bestätigt werden.
   - **Kann niemand vergleichen,** weil jede berechtigte Person nach den Daten von PAM begünstigt ist oder selbst
     erklärt hat, es zu sein, hält PAM das als `NO_COMPARER` fest (`SPEC-052`), und der Betreiber ordnet trotzdem zu,
     damit die Entzüge laufen. Solange zu diesem Restore kein Vergleich vorliegt oder der geltende `STATES_MISSING` ist,
     fragt PAM jede berechtigte Person, deren Begünstigung es nicht selbst erkennt, etwa weil ihr Grant mit dem Restore
     verloren ist. Fehlt eine Antwort, wartet die Zuordnung ohne Frist, und PAM eskaliert. Mit `NO_COMPARER` gilt
     dasselbe wie ohne Aufzeichnung, auch für schon bestätigte Entzüge. PAM eskaliert, bis eine nicht begünstigte Person
     berechtigt ist und den Vergleich nachholt; die Zuordnung bleibt dabei bestehen, gleich mit welchem Ergebnis.
     `NO_COMPARER` zählt für die Zuordnung als festgehaltener Vergleich, für die Freigabe der Restore-Sperre nicht;
     dafür gilt Nr. 5.
   **SSH-Schlüssel der Ziele** übergibt der Betreiber PAM sofort nach dem ersten Start mit der Angabe wieder
   (`SPEC-005`). Auf den Vergleich wartet das nicht, weil PAM damit allein liest und Vorgänge des Wegs `PAM` ausführt.
   Die Einträge der BLF stehen in den Zuordnungen und kommen mit ihnen zurück.
2. PAM legt berechtigten Personen Bindungen samt Sperren, Sperren der Adapterinstanzen, Zugriffsvorgaben, Abbildungen,
   Anträge, Grants samt Entzügen, Zugangssperren, Übergaben, Credential-Generationen, offene Verdachtsmeldungen zu
   Credentials, Sitzungen, Notfallregeln samt Auslösungen und Sperren, Überprüfungspläne, Überprüfungen und ruhende
   Objekte (LH-FA-15.a), Lücken und ungültige Nachweise (LH-FA-16.a), Übernahmen, aufgegebene Zuordnungen, Stilllegungen
   mit Rest, Feststellungen (`SPEC-039`, `SPEC-041`) und Vergleiche früherer Restores samt `hiddenObjectsPossible`
   (`SPEC-052`, `SPEC-006`) des wiederhergestellten Stands vor. PAM vergleicht sie mit dem Wiederherstellungsprotokoll,
   und die Personen gleichen den Rest gegen andere Nachweise außerhalb des Restore-Bereichs ab (LH-FA-17.a). Der
   Istzustand des Ziels genügt nicht.
3. Eine verlorene Sperre wird wieder gesetzt, außer sie diente allein einer verlorenen Stilllegung mit Rest; eine
   Bindung, deren eigener Stand oder der ihrer Adapterinstanz nicht belegt ist, behält `RESTORE_UNVERIFIED`, bis eine
   andere Person einen nachgereichten Beleg bestätigt. Jeder offene Freigabeantrag des wiederhergestellten Stands ist
   hinfällig; PAM erkennt ihn an der abweichenden `restoreId` (`SPEC-034`). Ein Grant ohne solchen Nachweis endet; sein
   Zugang wird entzogen. Eine Übergabe ohne Nachweis gilt als verbraucht. Ist eine Übernahme nicht belegt, behält die
   Bindung `RESTORE_UNVERIFIED` bis zum bestätigten Beleg. Ist eine Übernahme oder das Aufgeben einer Zuordnung mit dem
   Restore verloren gegangen, beginnt der Weg neu. Den Zugang der betroffenen Ressource führt PAM als verbleibende
   Exposition und eskaliert ihn, bis sie neu übernommen ist oder „Fehlen im Ziel feststellen“ erfüllt ist; ohne Bedarf
   entfernt ihn der Betreiber im Ziel. Stellt der Restore eine Löschfreigabe wieder her, prüft eine Person mit
   `RELEASE_REMOVAL`, ob sie noch gilt. Gilt sie nicht mehr, beendet PAM sie unter der Identität dieser Person mit
   `KEEP`. Verworfen wird dafür kein Auftrag, damit kein anderer geschuldeter Entzug aufgegeben wird. Von selbst erteilt
   PAM die Löschfreigabe dann nicht neu, wie nach einem verworfenen Entzug („Letzter Bedarf“). **Grenze:** Bis zu dieser
   Entscheidung kann ein wiederhergestellter Löschauftrag laufen, denn die BLF hält nur Erweiterungen zurück. Ist eine
   Stilllegung mit Rest verloren gegangen, besteht die Bindung mit ihren alten Aufträgen wieder; ihre ausführbaren
   Entzüge laufen, und PAM zeigt den berechtigten Personen, dass die Stilllegung verloren ist. Nach der Freigabe der
   Restore-Sperre beginnt „Mit Rest stilllegen“ (LH-FA-18.b) neu, wenn dessen Voraussetzungen noch gelten; sind alle
   Entzüge gelaufen, gilt „Neuaufbau“, Schritt 3. Hat die Sperre einer begonnenen Stilllegung den Restore überstanden,
   wird sie fortgesetzt oder abgebrochen: Fortsetzen, beginnend mit der erneuten Prüfung in Nr. 2, darf, wer sie
   beginnen dürfte, abbrechen, wer sie abbrechen dürfte. Beide Bestätigungen sind neu zu geben. Eine verlorene
   Feststellung wird neu getroffen; bis dahin besteht die Exposition. Ein anderer Vorgang ohne Nachweis bleibt gesperrt.
4. Kennt die BLF nach dem Restore andere Stände von Adapter und Konfiguration, auch solche, die erst nach der Sicherung
   galten, und ist nicht belegt, dass der geltende Stand deren Objekte liest, **wartet** die Bindung
   (`open-iam:SPEC-675` Nr. 3 b)): Entzüge laufen nach der Zuordnung der Zugänge (Nr. 1), gelten aber erst nach dem
   Warten als verifiziert und sind bis dahin verbleibende Exposition; Erweiterungen und Bestandsläufe laufen nicht. Die
   Bindung trägt dann `CAPABILITY_MISSING`. Das Warten endet mit dem fehlenden Nachweis, auch bei einem Start ohne die
   Angabe des Restores, oder mit einem Freigabeantrag der Art `APPROVAL`, dessen Inhalt für die BLF unverändert ist und
   der `NO_HIDDEN_OBJECTS` bestätigt (`SPEC-034`). Ist das Kennzeichen der BLF unbestimmt, etwa weil die Bindung nie
   freigegeben war, hilft kein Nachweis, sondern allein der Freigabeantrag.

   **Vor dem Wechsel auf einen anderen Stand** nach einem Restore, also vor einer anderen Fassung der Konfiguration oder
   einem anderen Adapter, bestätigt der Antrag `INVENTORY_CLEARED` oder `STATES_COVERED` (`SPEC-034`). Solange
   `hiddenObjectsPossible` steht, genügt `STATES_COVERED` nicht; dann ist statt `INVENTORY_CLEARED` auch
   `NO_HIDDEN_OBJECTS` zum freizugebenden Stand zulässig, etwa wenn die alte Bindung keinen Bestandslauf ausführen kann.
   Beides gilt auch, nachdem `NO_HIDDEN_OBJECTS` dieses `hiddenObjectsPossible` beendet hat, und nach einem Vergleich
   `MARK_UNDETERMINED` (`SPEC-052`), für jeden weiteren Wechsel, bis ein freigegebener Antrag `INVENTORY_CLEARED`
   bestätigt; der unbekannte Stand kann im Logeintrag weiter fehlen. Die Pflicht vor dem Wechsel gilt für „Geänderte
   Konfiguration“, Aktualisierung mit neuer Fassung und Nachfolge jeder Bindung, die beim Restore schon bestand oder
   eine solche abgelöst hat, auch über mehrere Nachfolgen, bis ein freigegebener Antrag dieser Bindung nach dem Restore
   `INVENTORY_CLEARED` bestätigt hat. Bei einer Nachfolge zählen Bestandslauf und Anträge der alten Bindung. Die BLF
   prüft diese Pflicht nicht. Vor einem Austausch der Komposition liegt der Bestandslauf oder der Nachweis schon vor,
   weil danach die Versionssperre keinen Lauf mehr zulässt.
5. Bei Bindungen ohne BLF-Anteil prüfen die Personen auch, ob die Bindung und jeder Teil ihres Bereichs noch gelten;
   eine nicht mehr geltende legt PAM vorher still. Gilt nur ein Teil nicht mehr, legt PAM die ganze Bindung still und
   baut sie mit dem geltenden Bereich neu auf. Ist alles entschieden, gibt eine andere Person frei. Vorher ist für jede
   Bindung nach „Erst vergleichen, dann Zugänge zuordnen“ ein Vergleich festgehalten, dessen geltendes Ergebnis weder
   `STATES_MISSING` noch `NO_COMPARER` ist, denn danach ergänzt kein Nachweis mehr einen Stand. Wer einen dieser
   Vergleiche gemacht hat, gibt nicht frei (`FOUR_EYES_VIOLATION`). PAM beendet `RESTORE_UNVERIFIED` an den belegten
   Bindungen nach Prüfung jedes Grants (Schritt 7), und die Person gibt die Restore-Sperre der BLF mit `RESTORE_RELEASE`
   frei. Vorher lehnt `ProvisioningAuthority` das ab.

**Grenze:** Einen Restore, den der Betreiber nicht angibt, erkennt PAM nicht in jedem Fall (LH-FA-17.a, „Restore
erkennen“); widerrufene Zugänge können dann wieder entstehen.

**Abweichungen:** Ein Auftrag der BLF führt nur aus, was PAM geändert hat; er stellt nichts Fehlendes wieder her und
entfernt nichts Zusätzliches (`open-iam:SPEC-677` Nr. 7). Entzüge laufen deshalb auch bei einer Abweichung weiter,
Erweiterungen ebenso, solange die Ressource besteht. Fehlt sie, endet eine Erweiterung ohne Schreibaufruf in
`QUARANTINED` mit `DRIFT_DETECTED` und wartet auf die Entscheidung; ein Entzug gilt dann als erfüllt, weil das Fehlen
nachgelesen ist. Nach einem Wechsel der Zugangsdaten, der Konfiguration, des Adapters oder seiner Version gilt ein
Fehlen erst als nachgelesen, wenn die BLF es nach `open-iam:SPEC-675` Nr. 5 b), Nr. 6 und Nr. 7 c) als belegt behandelt.
PAM meldet jede Abweichung und führt sie als `DriftRecord` (`SPEC-030`). Zusätzliche Mitglieder und Werte und solche mit
unbekannter Richtung sind unbekannte Exposition; PAM eskaliert sie, bis sie beseitigt sind. Ein Grant, dessen Zugang
fehlt, gilt nicht als bereit. An einer fehlenden oder deaktivierten Ressource fehlt der Zugang jedes Grants.
`DriftHandler` antwortet in dieser Reihenfolge:

| Lage | Antwort |
|---|---|
| An der Ressource ist eine Übernahme offen; eine vorliegende Entscheidung bleibt unverwendet, weil jede Antwort dann wie diese wirkt (`open-iam:SPEC-675` Nr. 5 d) (4)) | `REPORT_ONLY` |
| Ein Begrenzungsfeld weicht ab, für das kein Wert verlangt ist | `REPORT_ONLY` |
| Entscheidung `RESET_VALUE` oder `RECREATE` liegt vor und ist noch nicht verwendet | `RESTORE` |
| Ein Begrenzungsfeld zeigt Zusätzliches oder eine unbekannte Richtung | `REPORT_ONLY` |
| Zusätzliches oder unbekannte Richtung, und die Bindung erlaubt es mit `removeSurplus` oder die Entscheidung `REMOVE_SURPLUS` liegt vor | `RESTRICT` |
| Sonst | `REPORT_ONLY` |

`RESTRICT` entfernt Überzähliges, auch einen nicht verlangten Wert; einen verlangten Wert setzt es nur, wenn das
verengt. Beide Antworten können eine von Hand gesetzte Begrenzung aufheben. Ohne verlangten Wert bereinigt der Betreiber
sie deshalb im Ziel, oder ein Grant verlangt den Wert; mit verlangtem Wert ist `RESET_VALUE` nötig. `removeSurplus` wird
mit der Bindung freigegeben; ohne Angabe gilt `false`. Sonst entscheidet eine berechtigte Person (LH-FA-14):

- **`REMOVE_SURPLUS`:** Zusätzliches wird entfernt.
- **`END_MISSING`:** Jeder Grant, dessen schon bestätigter Zugang fehlt, endet; welche das sind, hält die Person in
  `affectedGrants` fest; PAM zeichnet den Sollzustand aus den verbleibenden Freigaben auf. Ein neuer Zugang verlangt
  einen neuen Antrag.
- **`RESET_VALUE`:** Ein abweichender Wert wird auf den Wert gesetzt, den die gültigen Freigaben tragen. Zulässig nur,
  wenn sonst nichts fehlt und die Ressource besteht und aktiv ist, weil `RESTORE` alles Fehlende wiederherstellt.
  Zusätzliches entfernt `RESTORE` mit; PAM weist die Person darauf hin, und die Entscheidung umfasst es.
- **`RECREATE`:** Eine fehlende oder deaktivierte Ressource entsteht wieder oder wird aktiviert. Zulässig nur, wenn ein
  gültiger Grant sie verlangt und kein gültiger Grant an ihr einen fehlenden, schon bestätigten Zugang hat; vorher ist
  also `END_MISSING` nötig. Zusätzliches an einer deaktivierten Ressource ist vorher zu entfernen.

`Drift` nennt bei Feldern nur Namen und Richtung. Die Person stellt deshalb den Zustand im Ziel fest und hält ihn mit
Zeitpunkt im Eintrag fest. PAM verwendet die Entscheidung nur, solange diese Feststellung nicht älter als
`maxEnvironmentAge` ist.

Eine Entscheidung gilt nur für eine Abweichung, die nichts nennt, was der Person nicht vorlag; sonst ersetzt ein neuer
Eintrag ohne Entscheidung den bisherigen. PAM prüft ihre Voraussetzungen beim Antworten erneut und verwendet
`RESET_VALUE` und `RECREATE` je einmal. Unmittelbar nach jeder Entscheidung beginnt PAM einen Bestandslauf; er legt die
Abweichung erneut vor, und PAM antwortet nach der Entscheidung. Der Eintrag endet, wenn die BLF für die Ressource nach
einem späteren Lesen `inSync` meldet; solange an ihr ein Auftrag, ein Entzug oder eine Behandlung aussteht, tut sie das
nicht. Führt die BLF die Ressource nicht mehr, endet er, wenn PAM ihr Fehlen durch Lesen belegt oder „Fehlen im Ziel
feststellen“ erfüllt ist.

Kein Zugang entsteht von selbst wieder. **Grenze:** Zeigt ein Begrenzungsfeld Zusätzliches oder eine unbekannte
Richtung, entfernt PAM auch anderes Zusätzliches derselben Ressource nicht von selbst, etwa ein fremdes Mitglied;
`RESET_VALUE` höbe zugleich die Begrenzung auf. Soll sie bleiben, bereinigt der Betreiber das Übrige im Ziel. PAM
bemerkt eine Änderung im Ziel erst mit dem nächsten Auftrag oder Bestandslauf. Ändert sich ein Feldwert zwischen
Feststellung und Antwort erneut, bemerkt PAM das nicht.

**Geänderte Konfiguration:** Jede Bindung nutzt die Fassung der Konfiguration, die für sie freigegeben ist (`SPEC-005`).
Eine neue Fassung der Adapterinstanz ist für sie ein Entwurf ohne Wirkung: Nachweise zählen weiter, und Entzüge laufen
mit der freigegebenen Fassung. Soll die Änderung einen laufenden Betrieb sofort anhalten, sperrt eine berechtigte Person
zusätzlich die Adapterinstanz. Die Übernahme geschieht je Bindung:

1. Die neue Fassung ändert keine Einstellung mit `IDENTIFYING`, sonst ist eine Ablösung nötig (LH-FA-18.b). Für sie
   liegen Nachweise vor, und die Eignungsprüfung (Schritt 5) ist mit ihr bestanden.
2. Ein Freigabeantrag der Art `CONFIGURATION` nennt die Fassung und ihre Nachweise und wird nach Schritt 6 freigegeben.
   Er setzt eine `ACTIVE` Bindung und eine andere als die freigegebene Fassung voraus; sonst ist `APPROVAL` nötig. Mit
   BLF-Anteil verlangt die BLF dafür den Nachweis der neuen Fassung und den bestandenen Fall `PTC-CT-08` für beide;
   sonst ist die Freigabe `CAPABILITY_MISSING`, und die geltende Fassung läuft weiter (`open-iam:SPEC-675` Nr. 5 b)).
3. `BINDING_REVALIDATION` steht vor der Freigabe. Danach setzt eine Transaktion `approvedConfigDigest`,
   `approvedEnvironment` und `approvedEvidence` mit den Werten des Antrags, und PAM prüft jeden Grant wie nach einer
   erneuten Freigabe (Schritt 6).

Ein Vorgang des Wegs `PAM`, der schon begonnen hat, endet mit der Fassung, unter der er begann. Für ihn und die Entzüge,
die zu ihm gehören, etwa die Entwertung eines alten Credentials, zählen die Nachweise dieser Fassung weiter. Andere
Sperrgründe der Bindung bestehen nach der Übernahme fort. Eine geänderte Einstellung gilt nur für neue Aufrufe und
verkürzt keine bestehende Sperre. Ein laufender Auftrag der BLF beginnt nach der Übernahme mit der neuen Fassung neu.
Auch eine erneute Freigabe (Schritt 6) legt die Fassung fest, die dabei geprüft wurde; für sie gelten die Bedingungen
aus 1 und die Nachweise aus 2.

**Offene Entzüge vor einem Wechsel:** Nach einem Wechsel der Fassung, des Zugangs oder der Adapterversion und nach einer
Nachfolge belegt das Fehlen einer Ressource ihren Entzug in der BLF unter Umständen nicht mehr. Deshalb gilt:

- **Vor einem geplanten Wechsel** führt PAM einen vollständigen Bestandslauf durch und bringt offene Entzüge zu Ende.
  Einen neuen Zugang ordnet der Betreiber erst danach zu; das ist seine Pflicht, PAM erkennt den Wechsel erst
  nachträglich.
- **Der Antrag** nennt den letzten vollständigen Bestandslauf und jeden offenen Entzug (`SPEC-034`), wenn Fassung,
  Zugangsdaten oder Adapterversion vom freigegebenen Stand abweichen, und bei jeder Nachfolge. Beide Personen bestätigen
  ausdrücklich, dass der Wechsel trotz dieser Entzüge oder ohne einen solchen Lauf geschieht. Offene Entzüge verhindern
  den Wechsel nicht, weil sie den neuen Zugang brauchen können oder der bisherige kompromittiert sein kann.
- **Danach** bleibt jeder nicht bestätigte Entzug verbleibende Exposition und wird eskaliert.

**Zulassung des Adapters:** Der Betreiber führt eine **Adapterquelle** mit den Freigaben und Sperren aller Adapter der
Installation (`SPEC-024`). Sie liegt außerhalb der Datenhaltung, ist im Betrieb lesbar und gilt für jeden Mandanten,
auch für einen später angelegten. PAM fragt sie vor jedem eigenen Aufruf eines Adapters, auch vor seiner Umgebungs- und
Vorschauabfrage, und vor jeder Freigabe. Die BLF fragt über `ConnectorAdmission` vor jedem Lesen und vor jedem
schreibenden Zielaufruf (`open-iam:SPEC-677` Nr. 2 a) 6.). Vor der ersten Zulassung läuft kein Code des Adapters.

- **Gesperrt oder nicht freigegeben:** Der Adapter wird nicht aufgerufen, auch nicht für Entzüge; die betroffenen
  Zugriffe sind verbleibende Exposition und werden eskaliert. Seine Bindungen bleiben `ACTIVE` und tragen die
  Freigabesperre nach Schritt 9. Aufträge der BLF warten, ohne einen Versuch zu verbrauchen.
- **Quelle nicht lesbar:** Hat der Prozess vorher eine Zulassung gelesen, laufen Lesen und Entzüge bis zu einer Frist
  weiter, die der Betreiber festlegt (`outageLimit`, höchstens 24 Stunden). PAM setzt keinen eigenen Wert; ohne Angabe
  ist sie 0, und nichts läuft. Erweiterungen und neutrale Aufträge schreiben nicht, und eine Übernahme sendet nichts,
  auch keinen Entzug, außer die Ressource war schon vor ihr eine eigene. Ein Entzug, der nicht laufen kann, ist
  verbleibende Exposition und wird eskaliert. War die letzte Antwort eine Abweisung, gilt sie fort. Nach einem Neustart
  während des Ausfalls läuft nichts, bis die Quelle antwortet.
- **Nicht erzeugbar oder abweichend:** Scheitert das Erzeugen nach der Zulassung oder weicht der Adapter von seiner
  Beschreibung ab, wird er nicht aufgerufen (`PAM_ADAPTER_UNUSABLE`). Auch seine Entzüge warten dann ohne verbrauchten
  Versuch; PAM führt sie als verbleibende Exposition und eskaliert sie. Ein gescheitertes Erzeugen wiederholt PAM mit
  der nächsten Frage an die Quelle; eine Abweichung endet erst mit einem Neustart, nach dem Adapter und Beschreibung
  übereinstimmen.
- **Sperren** darf eine Person allein; die Sperre wirkt ab dem nächsten Aufruf. **Aufheben** verlangt zwei: Eine hält
  die Behebung mit Beleg fest, eine andere gibt sie frei. Beides geschieht in der Adapterquelle, mit einer Berechtigung
  für die ganze Installation, die allein der Betreiber vergibt; keine Berechtigung in einem Mandanten enthält sie. PAM
  lässt eine Aufhebung nur gelten, wenn die Quelle zwei verschiedene Personen nennt; ein verschwundener Eintrag hebt
  nichts auf (`SPEC-024`). Dasselbe gilt für eine neue Freigabe einer Version, deren Freigabe zurückgenommen war, denn
  sie wirkt wie eine Aufhebung. Wer nur für einen Mandanten berechtigt ist, sperrt dessen Bindungen oder
  Adapterinstanzen.
- **Nach dem Aufheben** laufen wartende Aufträge von selbst weiter; eine erneute Freigabe je Bindung ist dafür nicht
  nötig, außer sie ist aus einem anderen Grund gesperrt, etwa für „Mit Rest stilllegen“ (LH-FA-18.b). Die Freigabesperre
  endet wie jede selbsttätige, also erst nach neuer Lesung der Zielumgebung und Prüfung jedes Grants. Weicht das
  Artefakt vom freigegebenen ab, gilt zusätzlich `ADAPTER_ARTIFACT_CHANGED`.
- **Nachweis:** Person, Grund, Zeitpunkte und Beleg hält allein die Adapterquelle. PAM und die BLF nennen in jedem
  Mandanten nur die Kennung der Sperre; PAM zeigt dort außerdem ihren Beginn und ihr Ende.

**Pflicht des Betreibers bei Verdacht gegen den Code:** Ein im Betrieb gesperrter Adapter ist schon geladen und kann
Zugangsdaten behalten haben. Sicher ist die Installation erst, wenn sie ohne ihn neu gestartet ist und seine
Zugangsdaten gewechselt sind. **Grenze:** Ein Zielaufruf unmittelbar nach der letzten Frage kann noch hinausgehen. Hat
ein Prozess eine Sperre vor dem Ausfall der Quelle nicht mehr gelesen, kann ihr Adapter bis zum Ende von `outageLimit`
weiter lesen, entziehen und Zugangsdaten erhalten.

**Rückweg einer gesperrten Bindung:**

1. Eine berechtigte Person hält die Behebung mit Beleg in `blockReason` der Bindung fest.
2. Die Bindung wird erneut vorgelegt (Schritt 4) und geprüft (Schritt 5). Den Revisionsstand liest PAM über `binding`.
3. Freigegeben wird über einen Freigabeantrag (Schritt 6), der die Behebung nennt. `ProvisioningAuthority` erlaubt dabei
   `BINDING_REOPEN` nur, wenn die Behebung in `blockReason` festgehalten ist und die freigebende Person die gesonderte
   Berechtigung dafür hat.

**Grenze:** Die Isolation zwischen Instanzen ist logisch; Adaptercode läuft im Prozess des Consumers. Von den
spezialisierten Verträgen des Wegs `PAM` sind die für `CREDENTIAL_ROTATION` (`SPEC-043`), `DYNAMIC_CREDENTIAL`,
`CREDENTIAL_REVOCATION` (`SPEC-056`), `RIGHTS_OBSERVATION` (`SPEC-123`) und die für Sitzungen (`SPEC-068`) festgelegt;
`CREDENTIAL_RELEASE` braucht keinen eigenen. Für jede Bindung gilt außerdem §6.

### LH-FA-18.b — Aktualisierung und Ablösung eines Adapters

**Aktualisierung** ist der Wechsel auf eine neue oder frühere Version desselben Adapters mit unveränderten
Ressourcenklassen. **Ablösung** ist der Wechsel auf einen Adapter mit anderer Adapterkennung oder auf eine Version, die
andere Ressourcenklassen verlangt. Ein anderer Endpunkt, ein anderer Verwaltungsbereich oder ein anderer Wert einer
Einstellung mit `IDENTIFYING` (`SPEC-001`) verlangt ebenfalls eine Ablösung; der Austausch der Komposition entfällt
dabei.

**Aktualisierung.** Eingabe ist eine Komposition mit geänderter `connectorVersion`. **Schritte:**

1. **Austausch.** Belegt die neue Version `FIND` und `REVOKE` nicht auch für Leases der bisherigen (`SPEC-056`), zieht
   vorher eine berechtigte Person die Herausgaberegeln für dynamische Credentials zurück und ordnet das Ende der Leases
   an, und der Austausch wartet darauf; ohne das bleiben sie eskalierte Exposition. Dasselbe gilt mit den Sitzungsregeln
   für `OBSERVE`, `WITHDRAW` und `TERMINATE` und laufende Sitzungen (`SPEC-068`). Außerdem vergleicht der Betreiber
   vorher `configurationKeys` beider Versionen. Verlangt die neue einen anderen oder zusätzlichen Wert mit
   `IDENTIFYING`, ist es eine Ablösung. Verlangt sie andere Einstellungen mit `TECHNICAL`, entsteht nach dem Austausch
   eine neue Fassung der Konfiguration, die mit Schritt 4 freigegeben wird. Der Betreiber beendet alle Prozesse der
   Installation und startet sie mit der neuen Komposition (`open-iam:SPEC-675` Nr. 3 c)). Eine Komposition enthält je
   Adapterkennung eine Version; damit stellt der Austausch alle Adapterinstanzen gemeinsam um. Eine Komposition, die nur
   einen Teil der Adapterinstanzen umstellt, enthält zwei Versionen und wird mit `PAM_ADAPTER_DUPLICATE` abgewiesen; der
   Betreiber setzt den Betrieb mit der bisherigen fort.
2. **Versionssperre.** Die BLF sperrt jede `ACTIVE` Bindung mit abweichender freigegebener Version mit
   `CONNECTOR_VERSION_CHANGED`. Bindungen ohne BLF-Anteil sperrt PAM bei der Initialisierung mit demselben Code.
   Bindungen anderer Adapter bleiben `ACTIVE`.
3. **Bestandsaufnahme.** PAM stellt je gesperrter Bindung offene Aufträge, Schreibsperren und unbekannte Ausgänge der
   BLF über `bindingResources` sowie eigene offene Credential- und Sitzungsvorgänge zusammen und legt sie den Personen
   aus Schritt 4 vor. Dabei wird nichts aufgehoben und nicht ins Ziel geschrieben.
4. **Erneute Vorlage und Freigabe** derselben `bindingId` nach LH-FA-18.a, Schritte 4 bis 6, mit unverändertem Ziel,
   Bereich, Klassen und `coordinationRef` und dem über `binding` gelesenen Revisionsstand. Die Fassung der Konfiguration
   darf wechseln; dann verlangt die BLF zusätzlich `PTC-CT-08` für beide Fassungen. Nachweise der vorigen Version zählen
   nicht. Weil sich die Durchsetzung geändert haben kann, gilt „Nach erneuter Freigabe“ aus LH-FA-18.a, Schritt 6.
5. **Fortsetzung.** Für Aufträge der BLF gelten Vorab-Abgleich, `RESUME` und die Klärung unbekannter Ausgänge nach
   `open-iam:SPEC-677` Nr. 3 und 5. Ein offener Vorgang des Wegs `PAM`, etwa eine Rotation, wird nur fortgesetzt, wenn
   seine Zuordnung und die Nachweise beider Versionen die Fortsetzung gemeinsam tragen; sonst bleibt er gesperrt. Bei
   einem Credential-Wechsel sind Prüfen und Beenden der alten Generation auch mit den Nachweisen der neuen Version
   zulässig (LH-FA-07.a), ebenso Suchen und Widerrufen einer Lease (LH-FA-06.a) und Beobachten und Beenden einer Sitzung
   (LH-FA-08.a).

**Entzüge während der Versionssperre:** Auch Entzüge schreiben bis zur erneuten Freigabe nicht. Die BLF meldet sie als
unerledigt, Schutzmaßnahmen zusätzlich mit `PROTECTIVE_MEASURE_BLOCKED`; PAM führt jeden davon betroffenen Zugriff als
verbleibende Exposition und eskaliert ihn (LH-FA-10).

**Ablösung.** Sie verlangt eine neue Bindung mit eigener `bindingId` und geschieht auf einem von zwei Wegen:

- **Nachfolge:** Die neue Bindung übernimmt Ressourcen, Bedarfe, offene Aufträge und Sperren in der BLF
  (`open-iam:SPEC-675` Nr. 7). Zulässig, wenn beide Bindungen einen BLF-Anteil haben, Endpunkt, `scope.parts` und
  `coordinationRef` gleich sind und kein Wert mit `IDENTIFYING` wechselt. Bestehende Zugriffe bleiben ohne
  Unterbrechung, außer über dynamische Credentials und Sitzungen: Deren Leases enden vorher (LH-FA-06.a), ebenso
  vermittelte Sitzungen (LH-FA-08.a).
- **Neuaufbau:** In jedem anderen Fall, oder wenn der Betreiber ihn wählt. Alle Zugriffe der alten Bindung enden vorher.

Beide beginnen mit der Freigabesperre `BINDING_RETIRING` an der alten Bindung; neue Zugriffe entstehen dort nicht mehr.

**Austausch der Komposition:** Hat die neue Bindung eine andere Adapterkennung, sind beide Adapter zugleich eingebunden;
der Betreiber entfernt den alten, sobald keine Bindung ihn mehr braucht. Bei einer anderen Version desselben Adapters
ist nur eine einbindbar (Schritt 1 der Aktualisierung):

- **Neuaufbau:** Der Austausch folgt erst nach der Stilllegung der alten Bindung (Schritt 3). Bleibt ein Rest, der sich
  nicht klären lässt, gilt „Mit Rest stilllegen“, oder eine berechtigte Person lässt den Austausch ausdrücklich zu. Die
  alte Bindung trägt danach die Versionssperre, ihre Entzüge stehen, und der Rest bleibt eskalierte Exposition, bis PAM
  sein Fehlen durch Lesen belegt oder „Fehlen im Ziel feststellen“ (LH-FA-18.a) erfüllt ist. Andere Bindungen dieses
  Adapters durchlaufen die Aktualisierung; brauchen sie ebenfalls andere Klassen, werden sie vor dem Austausch neu
  aufgebaut oder folgen ihm als Nachfolge.
- **Nachfolge:** Nachweise, Zuordnung der Klassen und der Zugangsdaten liegen vor dem Austausch bereit. Vorlage und
  Freigabe folgen unmittelbar danach. Dazwischen trägt die alte Bindung die Versionssperre, und auch Entzüge warten;
  dafür gilt „Entzüge während der Versionssperre“.

**Nachfolge. Schritte:**

1. **Vorgänge des Wegs `PAM` abschließen.** Offene Credential- und Sitzungsvorgänge der alten Bindung sind beendet und
   geklärt; sonst bleibt nur der Neuaufbau. Hat sie verwaltete Credentials, liegen passende Wechselregeln der neuen vor
   (LH-FA-07.a). Eine Ausnahme nennt „Dauerhaft gesperrter Adapter“.
2. **Vorlegen** nach LH-FA-18.a, Schritt 4. `replaces` nennt die alte Bindung mit ihrem über `binding` gelesenen
   Revisionsstand und die Zuordnung der Klassen, Felder und Schlüssel, `succession` (`SPEC-034`) die der Rechtenamen und
   Konten. Wer freigibt, bekommt sie vollständig angezeigt. Eigene Zeitgrenzen und Transporteinstellungen der alten
   Bindung gelten für die neue nicht: Der Betreiber trägt sie vorher unter der neuen `bindingId` ein und startet neu,
   sonst gelten die allgemeinen Werte (`SPEC-005`). PAM meldet beim Vorlegen, wenn die Werte beider Bindungen
   verschieden sind. Eine Lockerung meldet PAM dabei allein nach „Lockerung melden“ (`SPEC-005`), jeden anderen
   Unterschied weiter hier. PAM zeigt auch jede Regel der neuen Bindung, die eine Person freigegeben hat, die das für
   das Notfallziel der alten nach LH-FA-09.a nicht dürfte, auch Notfallregeln, und wiederholt das bei der Freigabe der
   Nachfolge. Die alte Bindung führt Entzüge bis zur Freigabe weiter aus, außer sie trägt nach einem Austausch die
   Versionssperre.
3. **Prüfen und freigeben** nach LH-FA-18.a, Schritte 5 und 6. Die BLF verlangt zusätzlich den bestandenen Fall
   `PTC-CT-08` für die Umsetzungen und Konfigurationen beider Bindungen und die Zuordnung der Zugangsdaten zur neuen.
   PAM setzt `BINDING_REVALIDATION` an der neuen Bindung vor `approveBinding`. Lehnt die BLF mit `BINDING_IN_USE` ab,
   ändert sich nichts; der Betreiber klärt die offenen Ressourcen oder wählt den Neuaufbau.
4. **Übergang.** Mit der Freigabe ist die alte Bindung `RETIRED`. PAM ordnet ihre Grants samt Entzügen, Zugangssperren,
   Abweichungen, Expositionen und den Stand ihrer Notfallziele samt Sperren, offenen und noch nicht nachträglich
   geprüften Auslösungen (`SPEC-086`) in einer Transaktion der neuen zu und übersetzt Zugriffsvorgaben, Abbildungen
   (LH-FA-02.a, „Nachfolge einer Bindung“) und Überprüfungspläne samt offenen Überprüfungen und ruhenden Objekten
   (LH-FA-15.a); für Befunde gilt LH-FA-14.a, „Stilllegung und Nachfolge“. Bis dahin übersetzt die BLF Bedarfe, die noch
   die alte nennen. Danach gilt „Nach erneuter Freigabe“ aus LH-FA-18.a, Schritt 6. Ursachen, die beim Anhalten der
   alten Bindung entstanden sind, gehen auf die neue über; PAM entfernt sie nach dieser Prüfung.
   - Ergibt die nachträgliche Prüfung einer übertragenen Auslösung `NOT_JUSTIFIED`, sperrt PAM die Person am neuen
     Notfallziel.
   - Eine übertragene Sperre gilt mit dem Zeitpunkt des Übergangs als `since`, denn wer vorher eine Regel für die neue
     Bindung freigab, sah sie nicht.
   - Hat das neue Ziel schon einen Stand, führt PAM beide zusammen: Auslösungen, Sperren und Prüfergebnisse aus beiden
     bleiben erhalten. `FREE` ist es nur, wenn beide es sind, mit dem späteren `freeSince`; sonst ist es `IN_USE`, wenn
     eines es ist, und andernfalls `RESTORING`.

**Dauerhaft gesperrter Adapter:** Soll ein gesperrter oder nicht mehr freigegebener Adapter nicht zurückkehren, ist die
Nachfolge auf einen anderen Adapter der Regelweg. Sie ruft den alten nicht auf, und seine wartenden Aufträge, auch
Entzüge, gehen auf die neue Bindung über (`open-iam:SPEC-675` Nr. 7 c)). Offene Vorgänge des Wegs `PAM` hindern sie hier
nicht, weil der alte Adapter sie nicht beenden kann: Der Antrag nennt sie in `openRemovals`, beide Personen bestätigen
sie wie offene Entzüge, und PAM ordnet sie der neuen Bindung als eskalierte Exposition zu, bis sie über den neuen
Adapter oder nach „Fehlen im Ziel feststellen“ (LH-FA-18.a) geklärt sind. Die übrigen Voraussetzungen gelten
unverändert, auch `PTC-CT-08` für beide Adapter. Liegt der Nachweis für den alten nicht schon vor, wird er allein an
einem getrennten Testziel ohne echte Zugangsdaten erbracht, nie in der Installation. Eine Bindung ohne BLF-Anteil hat
keine Aufträge in der BLF; sind noch Vorgänge offen, gilt „Bindung ohne BLF-Anteil mit Rest“. Ist für eine Bindung mit
BLF-Anteil keine Nachfolge zulässig, beseitigt sie das Hindernis nicht oder soll die Bindung ersatzlos enden, gilt „Mit
Rest stilllegen“.

**Mit Rest stilllegen:** Eine Bindung mit BLF-Anteil lässt sich auch mit offenen Aufträgen stilllegen, wenn kein
ausstehender Entzug mehr ausführbar ist (`open-iam:SPEC-675` Nr. 7 f)) und eine Nachfolge nicht zulässig ist, das
Hindernis nicht beseitigt oder nicht gewollt ist, weil die Bindung ersatzlos enden soll. Nicht mehr ausführbar ist jeder
Entzug, solange der Adapter für die Bindung nicht arbeiten kann, etwa weil er gesperrt, nicht freigegeben oder nicht
eingebunden ist, ein Nachweis fehlt oder die Bindung die Versionssperre trägt. Arbeitet er, sind es allein Entzüge in
`QUARANTINED`, solche, die auf die Transportabsicherung warten, solche hinter einem ungeklärten Aufruf ohne Nachweis
sicherer Fortsetzung und das Entfernen eines Begrenzungsfelds, solange die Erweiterungen der Bindung angehalten sind.
Lässt sich das Hindernis beheben, geht das vor, auch wenn die Bindung ersatzlos enden soll. Entzüge werden dabei
aufgegeben, und Rechte können im Ziel stehen bleiben. Deshalb verlangt es zwei Personen:

1. **Beginnen und prüfen.** Eine Person mit den Berechtigungen `BINDING_BLOCK` und `BINDING_ABANDON`, die an keiner
   Ressource und keinem Vorgang der Bindung begünstigt ist (Nr. 4), beginnt. Eine genügt, weil der Beginn nur
   einschränkt und ein Abbruch die Schutzmaßnahmen wieder einsetzt; sie darf danach eine der beiden Bestätigungen geben.
   PAM liest `bindingRemainder` und `bindingResources`, bevor es etwas ändert, und setzt mit dem Beginn die
   Freigabesperre `BINDING_RETIRING`; neue Zugriffe entstehen dann nicht mehr. Kann der Adapter arbeiten, beendet PAM
   zuerst alle Zugriffe nach „Neuaufbau“, Schritte 1 und 2, ohne zu sperren; erst wenn danach nur noch nicht ausführbare
   Entzüge offen sind, folgt Nr. 2. Ab dieser Prüfung nimmt PAM an der Bindung keinen Auftrag mit `RESUME` wieder auf.
   Eine Adaptersperre zählt nur, wenn die Zulassung mit `DENIED` antwortet; eine nicht lesbare Adapterquelle genügt
   nicht. Lässt sich der Adapter nicht erzeugen (`PAM_ADAPTER_UNUSABLE`), sperrt ihn vorher eine berechtigte Person,
   oder der Betreiber bindet ihn nicht mehr ein. Vor der Freigabe eines Restores und bei einem laufenden Auftrag beginnt
   PAM nicht.
2. **Bedarf beenden und sperren.** PAM hält zuerst fest, welche Schutzmaßnahmen enden werden und welche ihrer Wirkungen
   noch nicht bestätigt sind, etwa ein noch nicht deaktiviertes Konto. Dazu zählt auch der zuletzt verlangte Wert eines
   Begrenzungsfelds, der enger als der bestätigte und selbst nicht bestätigt ist, etwa ein früherer Ablauf. Die
   Reihenfolge hängt davon ab, ob der Adapter arbeiten kann:
   - **Er arbeitet:** PAM beendet jeden Grant, jeden Grundbedarf und jede Schutzmaßnahme der Bindung vor der Sperre,
     aber erst, wenn die BLF das Anhalten der Erweiterungen (`holdExtensions`) bestätigt hat; sonst könnte das Ende
     einer Schutzmaßnahme oder das Entfernen eines Begrenzungsfelds Zugang öffnen. Neue Entzüge, die dabei entstehen,
     laufen noch. PAM sperrt erst, wenn jeder Entzug verifiziert oder nicht mehr ausführbar ist, denn unter der Sperre
     scheitert ein neuer Auftrag nicht mehr an seinem Hindernis und gälte auf Dauer als ausführbar. Ist nichts mehr
     offen und jede festgehaltene Wirkung bestätigt, gilt statt der Sperre „Neuaufbau“, Schritt 3.
   - **Er arbeitet nicht:** PAM sperrt zuerst und beendet den Bedarf danach.

   **Anhalten:** Die Ursache `BINDING_RETIRING` bleibt in der BLF bis zur zweiten Bestätigung gesetzt, auch unter der
   Sperre, die sie nicht ersetzt. Ohne sie gälte das Entfernen eines Begrenzungsfelds wieder als ausführbar, und die
   Bestätigung wäre `BINDING_IN_USE`. PAM prüft sie vor jeder Bestätigung an `extensionHold.causes` aus `binding` und
   setzt sie erneut, wenn sie fehlt.

   PAM sperrt mit `blockBinding` unter der Identität der beginnenden Person und prüft danach noch einmal, dass kein
   Entzug ausführbar ist; sonst gilt der Abbruch. Eine vorgelegte Nachfolgerin legt es still.
3. **Rest zeigen.** PAM liest den Rest neu und zeigt jede offene Ressource mit den betroffenen Zugriffen und
   Begünstigten, jede offene Abweichung (`SPEC-030`), jeden ungeklärten Aufruf und wie viele davon keine Frist haben
   (`unboundedCalls`), die offenen Vorgänge des Wegs `PAM`, die endenden Schutzmaßnahmen, jede nach Nr. 2 festgehaltene,
   nicht bestätigte Wirkung und den Grund, warum der Adapter nicht arbeiten kann oder ein Entzug nicht ausführbar ist,
   bei `TRANSPORT_NOT_SECURED` aus den Aufträgen. Gelingt die Lesung der Umgebung, obwohl eine Schutzwirkung nicht
   bestätigt ist, weist PAM darauf hin, dass sie nach einem Abbruch noch durchgesetzt werden kann. Kann PAM den Rest
   nicht vollständig zeigen, nimmt es keine Bestätigung an.
4. **Bestätigen.** Zwei verschiedene Personen mit der Berechtigung `BINDING_ABANDON` bestätigen nacheinander denselben
   Rest (`SPEC-041`). Wer nach „Fehlen im Ziel feststellen“ (LH-FA-18.a) an einer Ressource oder einem Vorgang des Rests
   begünstigt ist, darf es nicht, denn der eigene Zugang kann dabei bestehen bleiben; auch die dortige Regel für einen
   Restore ohne Angabe der Begünstigten gilt. PAM prüft beide Personen vor jedem Aufruf und ruft `abandonBinding` unter
   der Identität der handelnden auf. Ändert sich der Rest oder der Grund, beginnt das Bestätigen neu. Wartet ein Entzug
   auf die Transportabsicherung, liest PAM beim Sperren und vor jeder Bestätigung die Umgebung mit der Einstellung der
   Bindung, denn der Auftrag zeigt unter der Sperre weiter den alten Grund. Scheiterte die Lesung beim Sperren an der
   Absicherung und gelingt sie jetzt, ist die Verbindung wieder gesichert, und die Stilllegung wird abgebrochen. In
   jedem anderen Fall sagt die Lesung über den Weg der BLF nichts, weil PAM mit anderen Zugangsdaten und eigenen
   SSH-Einträgen liest: PAM zeigt den Personen ihr Ergebnis neben dem Grund am Auftrag, und sie dürfen bestätigen.
5. **Danach** ist die Bindung endgültig `RETIRED`, auch wenn der Adapter zurückkehrt. Aufgegeben heißt nicht bestätigt:
   PAM führt jeden Zugriff mit offenem Entzug, jede nach Nr. 2 festgehaltene, nicht bestätigte Wirkung, jede offene
   Abweichung und jeden offenen Vorgang weiter als eskalierte Exposition. Sie endet erst, wenn der Betreiber den Zugang
   im Ziel entfernt hat und „Fehlen im Ziel feststellen“ erfüllt ist, bei einer nicht bestätigten Wirkung auch nach
   „Eingetretene Schutzwirkung feststellen“ (LH-FA-18.a). Wer stillgelegt hat, darf eine der beiden Personen sein.
   Bleibt sonst der Wert eines Begrenzungsfelds stehen, ist das keine Exposition, denn er gibt niemandem Zugang
   (`LIMIT`).
6. **Bereich.** Ohne ungeklärten Aufruf ist er sofort frei, sonst mit dem Ende der Frist, in der ein alter Aufruf noch
   wirken kann; diesen Zeitpunkt nennt `areaUntil` nach der Stilllegung. Fehlt eine Frist, bleibt er belegt, bis zwei
   Personen ihn freigeben. Bis dahin ist die Freigabe einer neuen Bindung im selben Bereich `BINDING_OVERLAP`, auch mit
   derselben `coordinationRef`; ausgenommen sind Bindungen mit nachgewiesener Koordination, die bei der Stilllegung
   schon freigegeben waren, und ihre Nachfolgerinnen. Zwei Personen können den Bereich früher freigeben, bei der
   Stilllegung oder danach: Sie stellen unabhängig vom Adapter fest, dass kein offener Aufruf im Ziel mehr wirken kann
   (`lateEffectsExcluded`). Für sie gelten Berechtigung, Ausschluss der Begünstigten und Ablauf aus Nr. 4. Einen
   ungeklärten Vorgang des Wegs `PAM` kennt die BLF nicht: Solange er noch wirken kann, gibt PAM im selben Bereich keine
   neue Bindung frei; das endet wie unter „Fehlen im Ziel feststellen“ (LH-FA-18.a), nicht mit `lateEffectsExcluded`.

**Abbruch einer Stilllegung mit Rest:** Solange eine Stilllegung mit Rest offen ist, legt PAM weder die Bindung noch
eine Nachfolgerin vor; beides verlangt erst den Abbruch. Kehrt der Adapter nach dem Sperren und vor der zweiten
Bestätigung zurück, ist die Verbindung nach Nr. 4 wieder gesichert oder bricht eine Person mit der Berechtigung
`BINDING_BLOCK` ab, verfallen die Bestätigungen. Ist die Antwort auf eine Bestätigung ausgeblieben, klärt PAM sie
vorher; nennt die BLF die Bindung schon `RETIRED`, gibt es keinen Abbruch mehr. Ist die Bindung noch nicht gesperrt,
erfasst PAM schon beendete Schutzmaßnahmen und den Grundbedarf zuerst wieder, und `BINDING_RETIRING` endet danach mit
Bestätigung wie beim Abbruch einer Ablösung. Ist sie gesperrt, endet es mit dem Abbruch, weil die Sperre alles weiter
anhält. PAM setzt die nach Nr. 2 beendeten Schutzmaßnahmen und den Grundbedarf wieder ein, auch einen schon nach
„Neuaufbau“, Schritt 3, entfallenen, diesen mit den Werten, die die letzte Freigabe verlangte; nicht bestätigte
Wirkungen bleiben festgehalten, bis sie bestätigt sind. PAM stellt den Freigabeantrag für den Rückweg der gesperrten
Bindung bereit, sobald dessen Voraussetzungen erfüllt sind; vor deren Freigabe sind sie wieder erfasst. Bis dahin laufen
auch die Entzüge nicht und bleiben eskalierte Exposition. Beendete Grants entstehen nicht wieder. Eine Person genügt,
weil der Abbruch niemandem Zugang gibt und erst zwei Personen die Bindung wieder freigeben.

**Bindung ohne BLF-Anteil mit Rest:** Sind an einer solchen Bindung noch Vorgänge offen und kann ihr Adapter sie nicht
mehr beenden, auch weil die Transportabsicherung scheitert, gilt der Ablauf „Mit Rest stilllegen“ entsprechend: Eine
nicht begünstigte Person beginnt, PAM zeigt die offenen Vorgänge, und zwei nicht begünstigte Personen bestätigen sie
(`SPEC-041`). Den Rest prüft allein PAM; nach der zweiten Bestätigung ruft es unter der Identität dieser Person, die
dafür auch `BINDING_RETIRE` braucht, `retireBinding` auf. Kann der Adapter einen Vorgang noch beenden, ist die
Stilllegung `BINDING_IN_USE`. Die Vorgänge bleiben eskalierte Exposition wie nach Nr. 5, und solange einer noch wirken
kann, gilt Nr. 6. Ohne offenen Vorgang genügt eine berechtigte Person.

Eine neue Bindung übernimmt aus der stillgelegten weder Aufträge noch Eigentum; für ihren Bestand gilt „Neuaufbau“,
Schritt 5.

**Neuaufbau. Schritte:**

1. **Zugriffe beenden.** PAM entzieht alle Zugriffe der alten Bindung und verifiziert den Entzug. Offene Vorgänge und
   unbekannte Ausgänge werden geklärt. Fortbestehender Bedarf wird nach Schritt 4 über die neue Bindung neu geprüft und
   bereitgestellt.
2. **Rest ausweisen.** Was sich nicht entziehen oder klären lässt, geht nicht auf die neue Bindung über. PAM führt es an
   seinem Grant als verbleibende Exposition und eskaliert es, bis PAM das Fehlen des Zugriffs durch Lesen belegt oder
   „Fehlen im Ziel feststellen“ erfüllt ist. Das Ende des Grants ändert daran nichts.
3. **Alte Bindung stilllegen.** PAM lässt den Grundbedarf einer Ressource entfallen, sobald ihre Entzüge verifiziert
   sind; einen zuletzt verlangten, engeren und nicht bestätigten Wert eines Begrenzungsfelds hält es vorher fest wie
   „Mit Rest stilllegen“ Nr. 2. Will eine berechtigte Person einen nicht ausführbaren Entzug verwerfen, lässt PAM ihn
   unmittelbar vorher entfallen; der Entzug bleibt dabei geschuldet, bis er verworfen ist. Eine berechtigte Person legt
   sie über `retireBinding` still; erst nach dem Erfolg in der BLF ist sie auch in PAM `RETIRED`. Ohne BLF-Anteil prüft
   die BLF nicht auf einen Rest; das prüft PAM vorher selbst. Solange ein Rest besteht, der nicht verworfen ist, ist das
   `BINDING_IN_USE`. Einen verworfenen und jede festgehaltene, nicht bestätigte Wirkung zeigt PAM der Person vorher an;
   sie hindern die Stilllegung nicht und bleiben Exposition. Dafür genügt eine Person, weil schon das Verwerfen eine
   Entscheidung ist und die Exposition erst nach zwei Feststellungen endet. Bei einer Bindung ohne BLF-Anteil mit
   offenen Vorgängen gilt „Bindung ohne BLF-Anteil mit Rest“. Bei `BINDING_IN_USE` bleibt die Bindung bestehen, damit
   der Entzug weiterläuft, und der Adapter bleibt in seiner Version eingebunden, außer der Austausch ist trotz Rest
   zugelassen. Ist kein ausstehender Entzug mehr ausführbar, gilt „Mit Rest stilllegen“.
4. **Neue Bindung freigeben** nach LH-FA-18.a. Eine stillgelegte Bindung zählt bei der Überschneidung nicht, außer ihr
   Bereich ist nach „Mit Rest stilllegen“ noch belegt. Ist die alte noch nicht stillgelegt, ist ein überschneidender
   Bereich `BINDING_OVERLAP`, außer beide führen eine nachgewiesene Koordination mit derselben `coordinationRef`. Sie
   ist nach der ersten Vorlage unveränderlich, deshalb verlangt `SPEC-006` sie von Anfang an.
5. **Bestand.** Verbleibende Ressourcen der alten Bindung, etwa Konten ohne Rechte, sind für die neue fremd und bleiben
   unverändert. Soll die neue Bindung eine davon verwalten, gilt „Übernahme einer vorhandenen Ressource“ (LH-FA-18.a).

**Abbruch:** Vor der Freigabe legt eine berechtigte Person die vorgelegte neue Bindung still. Hat PAM nach „Neuaufbau“,
Schritt 3, schon einen Grundbedarf entfallen lassen und steht an der Ressource deshalb das Entfernen eines
Begrenzungsfelds aus oder ist dort eine nicht bestätigte Wirkung festgehalten, erfasst PAM ihn zuerst wieder, mit den
Werten, die die letzte Freigabe verlangte; sonst verlöre das Konto mit dem Ende des Anhaltens etwa seinen Ablauf.
Festgehaltenes bleibt stehen, bis es bestätigt ist. `BINDING_RETIRING` endet danach mit Bestätigung; bereits entzogene
Zugriffe entstehen dadurch nicht wieder. **Grenze:** Ist eine solche Ressource im Ziel inzwischen gelöscht, legt die BLF
sie nach dem Abbruch neu an, ohne Rechte und mit den freigegebenen Begrenzungen.

**Grenze:** Die Versionssperre vergleicht die Texte von `connectorId` und `connectorVersion`. Ein neu gebautes Artefakt
mit unveränderter Version fällt über den gemessenen Prüfwert auf (`PAM_ADAPTER_NOT_APPROVED`). PAM ändert die Teile
einer laufenden Bindung nicht, obwohl die BLF das mit einer neuen Fassung zuließe; ein anderer Bereich verlangt eine
Ablösung.

---

### LH-FA-19.a — Komposition und gemeinsame Bereitmeldung

Wie PAM allein und zusammen mit anderen Fachdomänen betrieben wird und wann ein Zugang bereit ist, der auch von ihnen
abhängt. Eine **Voraussetzung** ist, was ein Grant außerhalb von PAM braucht, etwa eine Netzwerkfreigabe. Die Abbildung
nennt sie (`prerequisites`, `SPEC-088`), bei einem Notfall die Notfallregel (`SPEC-077`).

**Grundsätze:**

- **PAM läuft allein.** Es verlangt keine andere Fachdomäne und nennt in keinem Vertrag eine. Ohne Voraussetzung in der
  Abbildung gilt dieser Abschnitt nur für „Betriebsbereit“ und „Gesamtstatus“.
- **Jede Domäne entscheidet selbst.** PAM meldet einen Bedarf an und liest den Stand. Ob er erfüllt wird, entscheidet
  die andere Domäne nach ihren Regeln; eine Genehmigung in PAM ersetzt dort keine, und umgekehrt.
- **Nur eine aktuelle Bestätigung zählt.** Eine angenommene Anforderung, ein früherer Stand oder ausbleibender
  Widerspruch belegt nichts.
- **Kein Entzug wartet auf andere.** PAM entzieht seinen Teil, gleich was die andere Domäne meldet.

**Betriebsbereit:** Beim Start prüft PAM, ob die Komposition alles enthält, was jede Installation braucht: Kern,
Provisionierungsanbindung, `blf-provisioning` mit den nötigen Fähigkeiten (§6) und die Verträge, deren Fehlen
`PORT_NOT_CONFIGURED` ist. Die Provisionierungsanbindung nennt dafür die Versionen von `blf-provisioning`, die jede
nötige Fähigkeit umsetzen; eine andere oder nicht feststellbare Version zählt als fehlend. Fehlt etwas, meldet PAM die
Komposition als nicht betriebsbereit und nennt es; neue Zugänge entstehen nicht. Verträge, die nur einzelne Funktionen
brauchen, nennt es mit den Funktionen, die ohne sie fehlen.

**Voraussetzung freigeben:** Wer die Abbildung oder Notfallregel freigibt, sieht je Voraussetzung, welche Quelle sie
bestätigt, wie alt eine Bestätigung sein darf, wie oft die Quelle im Ziel nachliest und was bei ihrem Wegfall geschieht.
Ist ihre Quelle nicht eingebunden (`PORT_NOT_CONFIGURED`) oder `maxAge` nicht größer als deren `observationInterval`
(`SPEC-130`), ist die Fassung nicht freigebbar. Wer einen Antrag genehmigt, sieht dasselbe. Bei mehreren Abbildungen
gelten alle Voraussetzungen; nennen zwei dieselbe, also gleiche `sourceId` und `reference`, meldet PAM einen Bedarf an
und zeigt beide Namen; es gilt das kürzere Alter und das strengere Verhalten: `END` vor `WITHDRAW` vor `KEEP_ESCALATED`.

**Bereitstellen,** zusätzlich zu LH-FA-04.a:

1. **Anmelden.** Mit dem Entstehen des Grants zeichnet PAM je Voraussetzung einen Bedarf mit eigener Kennung auf und
   meldet ihn nach dem Festschreiben an (`require`, `SPEC-130`), auch vor dem Beginn des Fensters, damit die andere
   Domäne rechtzeitig entscheiden kann. `notBefore` und `notAfter` begrenzen dort die Wirkung. Wer den Antrag genehmigt,
   sieht, dass sie Empfänger, Ressourcen und Fenster schon dann erfährt. Eine Verlängerung hat eigene Bedarfe. Eine
   Wiederholung trägt dieselbe Kennung und bewirkt nichts Zweites.
2. **Abwarten.** Teile, die Zugang geben, stellt PAM erst bereit, wenn jede Voraussetzung bestätigt ist. Eine
   Voraussetzung darf deshalb nicht davon abhängen, dass PAM den Grant als bereit meldet.
3. **Bereit melden.** Unmittelbar vorher fragt PAM jede Voraussetzung erneut ab. Fehlt eine Bestätigung, ist der Grant
   nicht bereit (`PREREQUISITE_UNCONFIRMED`).
4. **Nutzen.** Jede Herausgabe und jede Zulassung verlangt, dass jede Bestätigung noch gilt. Ausgenommen ist in den
   Schritten 2 bis 4 allein, worauf ein Notfall nicht wartet.

**Unvollständig:** Ist eine Voraussetzung `provisionWithin` nach Beginn eines Versuchs nicht bestätigt, gilt
„Unvollständig“ (LH-FA-04.a): PAM nimmt die eigenen Teile zurück, die Zugang geben, und eskaliert. Ein noch offener
Bedarf bleibt angemeldet, und der neue Versuch beginnt, sobald jede Voraussetzung bestätigt ist. Bei einem Notfall über
Herausgabe oder Sitzung gilt die Frist seiner Regel (`SPEC-077`). Lehnt die andere Domäne endgültig ab (`REJECTED`,
`FAILED`), meldet PAM jeden Bedarf des Grants ab, eskaliert sofort, auch vor dem Beginn des Fensters, und beginnt nicht
von selbst neu; eine berechtigte Person stößt es an, dann mit neuen Bedarfen. In der anderen Domäne nimmt PAM selbst
nichts zurück.

**Laufend prüfen:** PAM fragt jeden angemeldeten Bedarf und jede offene Abmeldung mindestens einmal je `maxAge` ab, bei
einem bereiten Grant so oft, dass die Bestätigung nie älter als `maxAge` wird. Eine Änderung, die die Quelle meldet
(`changed`), löst sofort eine Abfrage aus; die Meldung selbst belegt nichts.

**Wegfall:** Meldet die Quelle, dass eine Voraussetzung nicht mehr besteht, nimmt PAM die Bereitmeldung sofort zurück,
lässt nichts Neues zu und eskaliert (`PREREQUISITE_LOST`). Was mit dem bestehenden Zugang geschieht, haben zwei Personen
vorab mit der Abbildung festgelegt (`onLost`):

- `END`: Der Grant endet, und PAM entzieht (LH-FA-10.a).
- `WITHDRAW`: PAM nimmt den Zugang mit den Maßnahmen 1 bis 4 aus LH-FA-10.a zurück, auch Überlebendes und bekannte
  Credentials. Grant und Bedarf bleiben; besteht die Voraussetzung wieder und ist die Rücknahme belegt, auch ein
  Wechsel, der auf andere Grants wartet, stellt PAM von selbst neu bereit, höchstens bis zum Ende des Grants. Was sich
  nicht beenden oder ohne Wechselregel nicht wechseln lässt, hält das nicht auf; es bleibt Exposition, und wer
  `WITHDRAW` freigibt, sieht das. Steht der Bedarf auf `FAILED` oder `ENDED`, gilt dasselbe wie bei einer endgültigen
  Ablehnung („Unvollständig“).
- `KEEP_ESCALATED`: Bestehendes bleibt bis zum Ende des Grants, Neues nicht.

**Vorübergehend ausstehend:** Meldet die Quelle nach einer Bestätigung `PENDING` oder `PARTIAL`, etwa weil jemand anders
dieselbe Ressource ändert, ist das kein Wegfall. PAM nimmt die Bereitmeldung sofort zurück und lässt nichts Neues zu;
Bestehendes bleibt. Dauert es länger als `maxAge`, eskaliert PAM.

**Nicht lesbar:** Antwortet die Quelle nicht, gilt die letzte Bestätigung bis `maxAge`. Danach ist der Teil unbekannt:
PAM nimmt die Bereitmeldung zurück, lässt nichts Neues zu und eskaliert. Bestehendes bleibt, denn ein Ausfall der Quelle
belegt keinen Wegfall.

**Abmelden vor dem Ende:** Es ist Teil einer Rücknahme. Frist, Eskalation (`PREREQUISITE_NOT_RELEASED`) und Status
`WITHDRAWAL_PENDING` gelten wie am Ende des Grants; mit diesem geht eine offene Abmeldung in den Entzug über. Einen
neuen Versuch hält sie nicht auf.

**Ende:** Mit dem Ende des Grants meldet PAM jeden Bedarf ab (`release`), sobald sein eigener Entzug begonnen hat, ohne
auf dessen Beleg zu warten. Die andere Domäne entzieht nach ihren Regeln. PAM führt das als eigene Maßnahme seines
Entzugs (`END_PREREQUISITE`, `SPEC-102`):

- Belegt ist sie, wenn die Quelle das Ende bestätigt oder sagt, dass ein anderer Bedarf dort weiter besteht
  (`RETAINED`).
- Ist sie nach `maxRevocationTime` offen, eskaliert PAM (`PREREQUISITE_NOT_RELEASED`). Der Gesamtstatus bleibt „Entzug
  ausstehend“, auch wenn PAM seine eigenen Rechte schon belegt entzogen hat; beides zeigt es getrennt.
- Wo ein anderer Abschnitt auf einen belegten Entzug wartet, zählt allein der eigene ohne `END_PREREQUISITE`, auch bei
  der Frage, wer begünstigt ist, beim Aufräumen nach einem Notfall und bei einem neuen Versuch. PAM zeigt den fremden
  Rest dabei an, auch wer einen Notfall auslöst, sieht ihn.
- Kann die Quelle das Ende auf Dauer nicht belegen, etwa weil sie ausgebaut ist oder den Bedarf nicht mehr kennt,
  stellen zwei nicht begünstigte Personen es fest (`EXPOSURE_END`, `SPEC-039`), nachdem sie im Ziel selbst nachgesehen
  haben. Zulässig ist das erst nach `maxRevocationTime`; ein ungeklärtes `require` oder `release` hindert es nicht.
  Solange die Quelle eingebunden ist, wiederholt PAM `release` und die Abfrage auch danach, bis sie das Ende bestätigt;
  meldet sie, dass der Bedarf noch besteht oder wirkt, ist die Maßnahme wieder `OPEN`. Begünstigt ist dabei, wer es
  durch den Grant war, gleich wie weit der eigene Entzug ist.

**Gesamtstatus:** PAM bildet ihn bei jeder Abfrage aus Grant, Bereitstellung, Entzug und Voraussetzungen (`SPEC-131`)
und speichert ihn nicht. Es gilt die erste zutreffende Zeile:

| Status | Bedingung |
|---|---|
| `WITHDRAWN` | Der Grant ist beendet, sein Entzug `REVOKED` |
| `WITHDRAWAL_PENDING` | Der Grant ist beendet, oder eine Rücknahme läuft und kein neuer Versuch hat begonnen |
| `READY` | Jeder Teil und jede Voraussetzung ist aktuell bestätigt |
| `PARTIAL` | Mindestens ein Teil oder eine Voraussetzung ist bestätigt oder kann schon wirken |
| `REQUESTED` | sonst |

Daneben nennt PAM immer jeden Teil mit unbekanntem Stand und, was von einer Rücknahme vor dem laufenden Versuch noch
offen ist (`openWithdrawal`); dieses eskaliert es weiter. Für `READY` zählt je Voraussetzung allein der Bedarf des
laufenden Versuchs; ein abgemeldeter steht in `openWithdrawal`. Für `WITHDRAWN` zählen alle. Unbekanntes verhindert
`READY` und `WITHDRAWN`; wessen Ende zwei Personen festgestellt haben, zählt nicht als unbekannt. Ein Grant, der nie
begonnen hat, ist nach seinem Ende `WITHDRAWN`, sobald auch seine Bedarfe beendet sind. Nach einer belegten Rücknahme
bei geltendem Grant nennt `code` deren Grund, damit er nicht wie ein neuer Zugang aussieht.

**Notfall:** Eine Notfallregel nennt ihre Voraussetzungen und für jede, ob der Notfallweg auf sie wartet (`required`)
oder ohne sie beginnt. Im zweiten Fall stellt PAM seinen Teil sofort bereit, zeigt der auslösenden Person die fehlende
Voraussetzung, und der Gesamtstatus bleibt `PARTIAL`. Eine Voraussetzung ohne Warten hindert weder Bereitstellen,
Bereitschaft (`SPEC-101`) noch Nutzung und löst weder „Unvollständig“ noch `onLost` aus; fehlt sie oder fällt sie weg,
zeigt PAM das und eskaliert. Bei `PROVISIONED` nennt die Regel jede Voraussetzung der Abbildung und legt `required` und
`onLost` für den Notfall selbst fest; fehlt eine, ist die Fassung nicht freigebbar. Nicht wartend ist nur zulässig, was
keinen Schutz bewirkt; das bestätigt, wer die Regel freigibt.

**Nachfolge, Neustart, Restore:** Bei der Nachfolge einer Bindung bleiben Bedarfe und ihre Kennungen gleich. Nach einem
Neustart fragt PAM jeden Stand neu ab, bevor es etwas als bereit meldet, und wiederholt offene An- und Abmeldungen. Nach
einem Restore liest es außerdem alle Bedarfe, die die Quelle für PAM führt (`needs`). Erst nach dem Abgleich der Grants
(LH-FA-17.a) übernimmt es für einen geltenden Grant je `reference` den zuletzt angemeldeten, nicht abgemeldeten Bedarf,
auch mit einer neueren Kennung, und meldet alle übrigen ab. Gibt es keinen, gilt bei einem Grant mit bereitgestelltem
Zugang „Wegfall“, sonst dasselbe wie bei einer endgültigen Ablehnung. Bis dahin meldet es nur Bedarfe von Grants ab,
deren Ende belegt ist. Ist die Liste nicht lesbar, eskaliert PAM je Quelle und wiederholt das Lesen.

**Personen:** Jede Handlung verlangt eine eigene Berechtigung.

| Handlung | Personen | Begünstigte |
|---|---|---|
| Voraussetzungen und `onLost` freigeben | zwei verschiedene, mit der Abbildung oder Notfallregel | wie dort |
| An- oder Abmelden eines Bedarfs | PAM selbst | – |
| Erneuten Versuch anstoßen | eine | zulässig |
| Ende einer Voraussetzung feststellen | zwei verschiedene | ausgeschlossen |
| Gesamtstatus ansehen | eine mit Berechtigung; der Empfänger für seinen Zugang | zulässig |

**Audit:** PAM hält jede An- und Abmeldung, jede Änderung eines Stands mit Zeitpunkt der Beobachtung, jede Rücknahme der
Bereitmeldung, die ausgelöste Maßnahme und jede Eskalation fest.

**Grenze:** PAM glaubt der Quelle. Dass eine Bestätigung stimmt, verantwortet die Anwendung, die sie anbindet. Zwischen
zwei Abfragen kann eine Voraussetzung unbemerkt fehlen, höchstens `maxAge` lang.

### LH-QA-05.a — Zeitgrundlage

Woher PAM weiß, wie spät es ist, und was gilt, wenn das unklar ist.

- **Eigene Uhr:** PAM nimmt jeden Zeitpunkt vom Port `Clock` der BLF. Zeitangaben eines Aufrufers oder eines Ziels
  belegen nie, dass eine eigene Frist noch läuft.
- **Abweichung:** Wie weit diese Uhr höchstens falsch geht, sagt die Zeitquelle der Anwendung (`SPEC-142`). PAM fragt
  sie mindestens einmal je Minute, dazu beim Start vor allem Neuen. Fehlt die Umsetzung, ist die Komposition nicht
  betriebsbereit (`PORT_NOT_CONFIGURED`).
- **Unklar:** Übersteigt die Abweichung `maxClockSkew` oder ist sie nicht bestimmbar, beginnt der Prozess nichts Neues,
  und alle Bindungen tragen `CLOCK_SKEW_EXCEEDED`, bei ausbleibender Antwort erst nach der zweiten Frage (`SPEC-142`).
  Entzüge laufen weiter; ein Grant, dessen Ende nach der eigenen Uhr erreicht ist, endet auch dann.
- **Sprung zurück:** Geht die Uhr hinter den letzten festgehaltenen Zeitpunkt des Mandanten um mehr als die doppelte
  `maxClockSkew` zurück, so weit zwei zulässige Uhren höchstens auseinanderliegen, gilt die Zeitlage als unklar, bis sie
  ihn wieder erreicht oder die Quelle danach eine zulässige Abweichung meldet. Ein beendeter Zugang lebt dadurch nicht
  auf.
- **Löschen nach Frist:** Was nach Ablauf einer Aufbewahrung zu löschen ist, auch im Wiederherstellungsprotokoll, löscht
  ein Prozess nur, wenn die Zeitquelle ihm unmittelbar davor eine zulässige Abweichung gemeldet hat.
- **Ohne PAM:** Ein hartes Ende im Ziel gilt auch, wenn PAM ausfällt (LH-FA-04.a, „Ablauf“). Alle anderen Fristen
  verlangen, dass PAM läuft.

### LH-QA-07.a — Veröffentlichung

Was eine Version von Open PAM ausmacht.

- **Artefakte:** Jedes ausgelieferte Modul erscheint als Maven-Artefakt mit Quellen, Dokumentation der öffentlichen
  Schnittstellen, Prüfsummen, Signatur, SBOM und der Angabe der MIT-Lizenz. Alle Module eines Release tragen dieselbe
  Version. Eine veröffentlichte Version wird nie geändert oder ersetzt.
- **Versionen** folgen SemVer 2.0. Öffentlich sind die Schnittstellen für Anwendungen und Adapter; was nicht dazu
  gehört, ist als intern gekennzeichnet. Eine Änderung, die eine bestehende Anwendung oder einen Adapter bricht, gibt es
  nur mit einer neuen Major-Version; was entfällt, ist mindestens eine Minor-Version vorher gekennzeichnet.
- **BLF:** Jede Version nennt den Bereich der BLF-Versionen, gegen den sie geprüft ist. Den Vertrag für Adapter zählt
  `pamContractVersion` (`SPEC-001`) für sich.
- **Vor dem Release** bestehen: ein eigenständiges Projekt je für Maven und Gradle, das nur die veröffentlichten
  Artefakte einbindet und PAM ohne Server, Broker und ohne IAM oder NET im eigenen Prozess betreibt; der Vergleich der
  Schnittstellen mit der vorigen Version; die Prüfung von Metadaten, SBOM und Lizenzen aller Abhängigkeiten; die
  Nachweise nach der folgenden Übersicht.

### LH-QA-09.a — Beobachtbarkeit und Datenschutz

Wie Betreiber und berechtigte Personen sehen, was offen ist, ohne dass dabei Vertrauliches austritt.

| Weg | Wofür | Personen und Mandant |
|---|---|---|
| Betriebssicht (`SPEC-143`) | einzelne Vorgänge eines Mandanten mit Ursache und zulässigen Schritten | allein mit Berechtigung |
| Metriken (§5) | Zahlen und Alter über die ganze Installation | keine |
| Logs und Spans (`SPEC-145`, `SPEC-147`) | Ablauf und Fehler | Mandant und Kennungen von PAM, nie eine Person |
| Nachweise (LH-FA-16.a) | wer was entschieden und getan hat | allein mit Berechtigung |
| Meldungen (LH-FA-16.a, „Eskalation“) | was eine Person jetzt tun muss | festgelegte Empfänger |

- **Kein Weg ersetzt einen anderen.** Geht ein Log, Span oder Messwert verloren, fehlt keine Aussage, die diese
  Spezifikation verlangt, und kein Vorgang ändert sich. PAM wartet nie auf ihren Empfang.
- **Betriebssicht:** Sie zeigt je Mandant offene Vorgänge, verbleibende Exposition, Freigabesperren, offene Meldungen,
  ausstehende Nachweise und die Grenzen je Mandant mit Messwert (LH-QA-10.a). Ansehen verlangt eine eigene Berechtigung;
  Namen von Konten und Rechten zeigt sie nur mit der Berechtigung für den Bestand (LH-FA-14.a), Begründungen nie. Eine
  Sicht über mehrere Mandanten gibt es nicht.
- **Nichts Vertrauliches:** Logs, Spans, Metriken, Fehlerantworten und die Textform (`toString`) jedes Typs enthalten
  kein Credential, keine `SecretRef`, keinen Nachweis, keine Begründung, keinen Namen und keine Kennung aus dem Ziel,
  keine Adresse und keine Aufzeichnungsreferenz. Vom Fehler eines Adapters oder Ports übernimmt PAM nur den Typ, nie den
  Text.
- **Beendete Vorgänge löschen:** Mit dem letzten Nachweis eines Vorgangs löscht PAM auch dessen eigene Datensätze, etwa
  Antrag, Genehmigungen, Grant, Übergaben, Sitzungen, Meldungen und Befunde. Es bleibt, was LH-FA-16.a länger behält,
  und was eine noch geltende Prüfung braucht, etwa Empfänger, Ressourcen, Operationen und Zeiten eines Grants für die
  gemeinsame Höchstdauer (LH-FA-03.a), ohne Begründung und Aufzeichnungsreferenz; endet die Prüfung, löscht PAM auch
  das. Von jeder `requestId` eines Aufrufers bleibt ein Prüfwert, damit PAM eine Wiederholung abweist. Das
  Wiederherstellungsprotokoll folgt LH-FA-17.a.
- **Grenze:** Kennungen von Personen vergibt die Anwendung. Ob sie ohne sie auf jemanden schließen lassen, kann PAM
  nicht prüfen.

### LH-QA-10.a — Betriebsgrenzen

Welche Werte der Betreiber vor der produktiven Nutzung festlegt (`SPEC-018`) und was PAM misst.

| Grenze | Beginn | Ende |
|---|---|---|
| `maxStartDelay` | Anlass eines Entzugs: Ende des Grants, Widerruf, Sperre | erste nötige Maßnahme erteilt oder festgestellt, dass keine nötig ist oder jede noch warten muss (`SPEC-144`) |
| `maxRevocationTime` | Beginn des Entzugs | jede verlangte Maßnahme belegt (LH-FA-10.a) |
| `maxEscalationTime` | Frist überschritten oder Hindernis erkannt | Meldung an die erste Stufe übergeben |
| `maxResponseTime` | Aufruf der Anwendung angenommen | Antwort, ohne die Zeit in Zielen und Ports |
| `maxOutage` | letzter Durchlauf der Entzüge im Mandanten | nächster Durchlauf, gleich in welchem Prozess |
| `loadProfile` | – | höchste zulässige Zahl von Bindungen, laufenden Grants, zugleich ablaufenden Grants und Vorgängen je Minute, über die ganze Installation |

- **Ohne Werte** gibt PAM nichts frei (`OPERATING_LIMITS_MISSING`). Dass die Werte in Last- und Ausfalltests gehalten
  haben, belegt der Betreiber; PAM prüft das nicht.
- **Messen:** PAM hält den Anlass dauerhaft fest, damit jeder Prozess und jeder Neustart dasselbe misst (`SPEC-144`).
  Zeit, in der PAM stillstand, zählt mit. Nach einem Restore beginnt sie bei `maxStartDelay` und `maxOutage` mit dessen
  Zeitpunkt, wenn der Anlass früher lag; für `maxRevocationTime` gilt LH-FA-10.a.
- **Überschreitung:** PAM meldet und eskaliert sie im Mandanten (`OPERATING_LIMIT_EXCEEDED`) mit Grenze und Messwert.
  Sie sperrt nichts und bricht nichts ab, denn ein Vorgang über der Grenze ist kein Beleg für einen unerlaubten.
  `loadProfile` und `maxResponseTime` gelten für die ganze Installation: Ihre Überschreitung meldet PAM allein der
  Anwendung für den Betreiber (`PamOperatorNotice`, `SPEC-144`) und als Metrik, ohne einen Mandanten zu nennen. Eine
  Eskalation nach LH-FA-16.a entsteht dafür nicht, und die Betriebssicht zeigt dazu nichts.
- **Folge für den Zugang:** Läuft PAM, ist ein beendeter Zugang ohne belegten Entzug spätestens nach `maxStartDelay` und
  `maxRevocationTime` überfällig. Ein Ausfall kommt hinzu; dort begrenzt allein ein hartes Ende im Ziel. PAM zeigt dem
  Betreiber beide Summen, mit und ohne `maxOutage`.
- **Grenze:** Einen eigenen Ausfall kann PAM erst danach melden. Währenddessen fehlen seine Messwerte; dass der
  Betreiber darauf achtet, nennt die Anwenderdokumentation.
- **Release:** Open PAM selbst wird gegen feste Werte geprüft (`SPEC-146`). Sie sind keine Voreinstellung.

### Übersicht — Qualitätsanforderungen und Rahmenbedingungen

Wo jede Anforderung geregelt ist und womit ein Release sie nachweist. Reale Ziele weist der jeweilige Adapter nach
(`SPEC-006`).

| Anforderung | Geregelt in | Nachweis im Release |
|---|---|---|
| LH-QA-01 | LH-FA-02.a „Nur Daten“ | Vorgaben, Abbildungen und Regeln mit Skript, Ausdruck und unbekanntem Feld werden abgewiesen, ohne Aufruf eines Ziels |
| LH-QA-02 | LH-FA-01.a „Subjekte“, `SPEC-135`, Tabellen „Personen“ aller Abschnitte, LH-FA-13.a „Technischer Zugang“ | je Port ein Aufruf aus fremdem Mandanten, ohne Berechtigung und, wo ausgeschlossen, durch eine begünstigte Person |
| LH-QA-03 | LH-FA-06.a, LH-FA-07.a, LH-QA-09.a, `SPEC-005` | markiertes Testsecret erscheint auch bei Fehler, Abbruch und Wiederholung in keinem Datensatz, Nachweis, Log, Span, Messwert und keiner Antwort |
| LH-QA-04 | LH-FA-12.a, „Neustart“ und „Restore“ der Abschnitte, LH-FA-17.a | simuliertes Ziel mit verspäteter Wirkung, unbekanntem Ausgang, gleichzeitigem Wechsel, verlorener Lease, fehlendem Nachweis; Abbruch nach jedem festgehaltenen Schritt; Restore auf einen früheren Stand |
| LH-QA-05 | LH-QA-05.a, LH-FA-04.a „Ablauf“ | Uhr zu weit vor und zurück, Zeitquelle ohne Antwort, Ablauf während eines Stillstands, hartes Ende im simulierten Ziel |
| LH-QA-06 | Architektur | Prüfung der Abhängigkeiten im Build; eigenständiges Projekt nach LH-QA-07.a |
| LH-QA-07 | LH-QA-07.a | dort |
| LH-QA-08 | LH-FA-18.a, `SPEC-001` bis `SPEC-006`, Testfälle an den Verträgen der Adapter | Testadapter, der unabhängig vom Kern allein gegen das veröffentlichte Testkit entsteht, mit bestandenen und absichtlich verletzten Fällen je Fähigkeit; zwei verschiedene Adapter und zwei Instanzen desselben zugleich, auch bei Ausfall einer davon |
| LH-QA-09 | LH-QA-09.a, LH-FA-16.a, §5 | Eskalation, Zugriff ohne Berechtigung, geänderter Nachweis, Ausfall des Audits, Löschen nach Frist |
| LH-QA-10 | LH-QA-10.a | Lauf mit `SPEC-146`, auch mit Ausfall eines Prozesses und eines Ziels |
| LH-RB-01 | LH-QA-07.a | eigenständiges Projekt im eigenen Prozess |
| LH-RB-02 | LH-FA-12.a, §6 | Vertragstests gegen die veröffentlichte BLF-Provisionierung |
| LH-RB-03 | LH-FA-18.a, `SPEC-004`, `SPEC-006` | nur simulierte Ziele; kein Produkt ist Voraussetzung |
| LH-RB-04 | LH-QA-07.a, `evidenceRetention` (`SPEC-018`) | Prüfung der Lizenzen; ohne Frist gibt PAM nichts frei; die Anwenderdokumentation nennt, welche personenbezogenen Daten PAM hält, wer sie sieht und wann es sie löscht |

## 2. Datenstrukturen und Schemas

Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).

Die Schemas nennen Felder und Typen in der Notation der BLF-Spezifikation, keine Serialisierung.

### SPEC-001 — PAM-Profil eines Adapters

Das Profil ist Selbstauskunft und begründet allein keine Freigabe. Zusammen mit dem `ConnectorDescriptor`, wenn der
Adapter einen Connector liefert, bildet es die **Beschreibung** des Adapters: Daten, die beim Bau entstehen, dem
Artefakt beiliegen und ohne seinen Code gelesen werden (`open-iam:SPEC-678` Nr. 1). `entryClasses` nennt die Klassen,
von denen die Funktion des Consumers eine erzeugt. Weicht der Deskriptor des erzeugten Connectors von ihr ab, wird der
Adapter nicht aufgerufen (`PAM_ADAPTER_UNUSABLE`); `PTC-CT-06` prüft das vorab. Ob das Profil zutrifft, belegen allein
Testkit und Nachweise; zur Laufzeit vergleicht PAM es nicht.

```text
PamAdapterProfile {
  connectorId: Text, connectorVersion: Text, pamContractVersion: Text, pamCompatibility: Text,
  capabilities: List<CapabilityDecl>, resourceClasses: List<ResourceClass>, environmentKeys: List<EnvironmentKey>,
  configurationKeys: List<ConfigurationKey>, entryClasses: List<Text>, rotations: List<RotationDecl>,
  issues: List<IssueDecl>, sessions: List<SessionDecl>, rights: List<RightsDecl>,
  stableAccountKeys: Set<Text>, targetIssuedIdentities: Set<Text>
}
CapabilityDecl { capability: Capability, class: Text, operations: Set<Text>, restrictions: List<Restriction> }
Restriction { field: Text, rule: UNSUPPORTED | ALLOWED_VALUES | MAX_SIZE, values: List<TypedValue>, max: Int? }
EnvironmentKey { name: Text, reach: TARGET | INSTANCE }
ConfigurationKey { name: Text, effect: TECHNICAL | IDENTIFYING }
```

- `connectorId` ist die Adapterkennung in der Form `<Maven-Gruppe>:<Name>`. Die Gruppe bindet sie an die Herkunft; der
  Name bleibt über alle Versionen gleich, auch bei geändertem Artefaktnamen.
- `connectorVersion` ist eine vollständige SemVer-2.0-Version. Liefert der Adapter einen Connector, sind beide Angaben
  textgleich mit denen seines `ConnectorDescriptor`.
- `pamContractVersion` hat die Form `Major.Minor`, `pamCompatibility` ist ein Versionsbereich, etwa `>=1.2.0 <2.0.0`.
- `resourceClasses` schlägt die Klassen nach `open-iam:SPEC-675` Nr. 1 vor; verbindlich werden sie mit der Freigabe der
  Bindung. Ohne Connector ist die Liste leer.
- In eine Ressourcenklasse gehört nur ein Feld, dessen Wert das Ziel beim Lesen vollständig und vergleichbar zurückgibt.
  Einen Wert, den es nicht, nur teilweise oder verändert liefert, etwa ein Passwort oder dessen Hash, kann die BLF nicht
  verifizieren; sie gibt eine Klasse mit einem solchen Feld nicht frei (`CAPABILITY_MISSING`, `open-iam:SPEC-675` Nr. 5
  b)). Solche Werte laufen über den Weg `PAM`.
- `environmentKeys` nennt die Merkmale der Zielumgebung, die ein Nachweis binden muss: Produktversion, Edition und jede
  Einstellung, von der eine deklarierte Fähigkeit abhängt, etwa die Pflicht zur Aufzeichnung. `reach` sagt, ob ein
  Merkmal für die ganze Zielinstanz gilt oder nur für den Bereich einer Adapterinstanz, etwa einen Realm. Ohne Angabe
  gilt `TARGET`.
- `configurationKeys` nennt jede Einstellung, die der Adapter liest; PAM weist jede andere ab. `TECHNICAL` ist eine
  Einstellung, die nur die Arbeitsweise betrifft, etwa die Seitengröße. Zeitgrenzen und Transportabsicherung sind keine
  Einstellung des Adapters (`SPEC-005`). `IDENTIFYING` ist eine, von der abhängt, welches Objekt oder Recht im Ziel
  gemeint ist, etwa die Schreibweise von Namen. Ohne Angabe gilt `IDENTIFYING`.
- `rotations` beschreibt je Klasse, wie das Ziel ein Credential wechselt (`SPEC-043`); ohne `CREDENTIAL_ROTATION` ist
  die Liste leer.
- `issues` beschreibt je Klasse die Ausgabe dynamischer Credentials (`SPEC-056`); ohne `DYNAMIC_CREDENTIAL` ist die
  Liste leer.
- `sessions` beschreibt je Klasse das Zulassen von Sitzungen (`SPEC-068`); ohne `SESSION_AUTHORIZATION` ist die Liste
  leer.
- `rights` beschreibt je Klasse, welche Wege zu einem Recht der Adapter liest (`SPEC-123`); ohne `RIGHTS_OBSERVATION`
  ist die Liste leer.
- `stableAccountKeys` nennt, unabhängig von `RIGHTS_OBSERVATION`, jede Klasse, deren Teile (`class` in `SPEC-088`) nur
  Konten ein Recht geben können, die im Ziel eine stabile, nie neu vergebene Kennung haben. Fehlt eine Klasse, die
  Konten ein Recht gibt, zeigt PAM das beim Freigeben der Bindung.
- `targetIssuedIdentities` nennt jede Klasse, deren stabile Kennung das Ziel selbst vergibt und niemand ändern kann.
  Fehlt eine Klasse, gilt ihre Kennung als änderbar (LH-FA-01.a).
- `restrictions` schließt Formen aus, die der Adapter nicht unterstützt: `UNSUPPORTED` das Setzen des Felds,
  `ALLOWED_VALUES` jeden anderen Wert, `MAX_SIZE` eine größere Zahl von Werten oder Mitgliedern. PAM weist eine Vorgabe
  ab, die dagegen verstößt, und schwächt sie nicht ab. Eine Einschränkung, die sich so nicht ausdrücken lässt, darf der
  Adapter nicht als unterstützt deklarieren: Er lässt die betroffene Operation im Profil weg.

### SPEC-002 — Umgebungsabfrage

Liefert der Adapter. Sie liest allein und schreibt nie ins Ziel.

```text
PamEnvironmentProbe { environment(instance: InstanceView, probeSecrets: SecretRef): EnvironmentResult }
EnvironmentResult = READ { values: Map<Text, Text> }
                  | UNREADABLE { cause: TARGET | INSTANCE | UNKNOWN, code: ErrorCode }
```

`READ.values` enthält genau die Schlüssel aus `environmentKeys`; fehlt einer oder kommt einer hinzu, gilt das Ergebnis
als `UNREADABLE` mit `UNKNOWN`. Werte sind keine Secrets. `cause` ist:

- `TARGET`, wenn das Ziel sich selbst als nicht betriebsbereit meldet;
- `INSTANCE`, wenn das Ziel antwortet, aber Zugangsdaten, Rechte oder Konfiguration der Adapterinstanz abweist;
- `UNKNOWN` in jedem anderen Fall, auch bei Zeitüberschreitung, fehlender oder nicht gesicherter Verbindung
  (`TRANSPORT_NOT_SECURED`) und Fehlern im Adapter.

### SPEC-036 — Vorschauabfrage

Liefert ein Adapter, der die Übernahme vorhandener Ressourcen anbietet (LH-FA-18.a). Sie liest eine einzelne Ressource
und schreibt nie ins Ziel.

```text
PamResourcePreview { preview(instance: InstanceView, probeSecrets: SecretRef, resource: ResourceRef): PreviewResult }
PreviewResult = FOUND { targetIdentity: Text, fields: Map<Text, TypedValue>, members: Set<Text>, active: Boolean? }
              | ABSENT
              | UNREADABLE { cause: TARGET | INSTANCE | UNKNOWN, code: ErrorCode }
```

- `ResourceRef` ist der Typ der BLF (`open-iam:SPEC-676`). `targetIdentity` ist die stabile Kennung in derselben
  Schreibweise, in der der Connector sie unter `identityField` zeigt (`open-iam:SPEC-678` Nr. 2).
- `fields`, `members` und `active` folgen dem Schema der Klasse und zeigen deren ganzen Umfang. Findet die Abfrage
  mehrere Objekte, fehlt die Kennung oder sieht ihr Konto nicht alles, ist das Ergebnis `UNREADABLE`, bei mehreren
  Objekten mit dem Code `RESOURCE_IDENTITY_AMBIGUOUS`. Für `cause` gilt `SPEC-002`.
- Den Wert eines Felds mit `secret` liefert sie nicht, nur dessen Namen mit leerem Wert.
- Das Ergebnis dient allein der Vorschau. Es ist weder Eigentumsnachweis noch Nachweis nach `SPEC-006`; die BLF prüft
  vor jedem Schreiben selbst.

### SPEC-003 — Fähigkeiten

Der Weg `BLF` führt einen dauerhaften Sollzustand über die BLF-Provisionierung. Der Weg `PAM` nutzt einen
spezialisierten Vertrag ohne automatische Wiederholung (LH-FA-12).

| Fähigkeit | Bedeutung | Weg |
|---|---|---|
| `IDENTITY_MANAGEMENT` | Identitäten im Ziel verwalten | `BLF` |
| `RESOURCE_MANAGEMENT` | Privilegierte Ressourcen im Ziel verwalten | `BLF` |
| `ACCOUNT_MANAGEMENT` | Konten verwalten | `BLF` |
| `ROLE_MANAGEMENT` | Rollen und Rollenzuordnungen verwalten | `BLF` |
| `GRANT_MANAGEMENT` | Befristete Berechtigungen im Ziel verwalten | `BLF` |
| `RECONCILIATION` | Bestand vollständig lesen und abgleichen | `BLF` |
| `ABSOLUTE_EXPIRY` | Ziel setzt den Ablauf ohne Mitwirkung des Frameworks durch | Eigenschaft |
| `OPERATION_RESTRICTION` | Ziel begrenzt zulässige Operationen | Eigenschaft |
| `MFA_ENFORCEMENT` | Ziel erzwingt MFA | Eigenschaft |
| `NO_CREDENTIAL_DISCLOSURE` | Zugang ohne Offenlegung des Credentials | Eigenschaft |
| `SESSION_RECORDING` | Ziel erzwingt Aufzeichnung | Eigenschaft |
| `EXCLUSIVE_SESSION_PATH` | Zugang allein über die vermittelte Sitzung (LH-FA-08) | Eigenschaft |
| `CREDENTIAL_RELEASE` | Vorhandenes Credential herausgeben (LH-FA-06) | `PAM` |
| `DYNAMIC_CREDENTIAL` | Kurzlebiges Credential ausgeben | `PAM` |
| `CREDENTIAL_ROTATION` | Credential-Generation wechseln | `PAM` |
| `CREDENTIAL_REVOCATION` | Credential oder Lease widerrufen | `PAM` |
| `RIGHTS_OBSERVATION` | Effektive Rechte und privilegierte Konten lesen (LH-FA-05, LH-FA-14) | `PAM` |
| `SESSION_AUTHORIZATION` | Neue Sitzung autorisieren | `PAM` |
| `SESSION_OBSERVATION` | Sitzungen und ihren Status beobachten | `PAM` |
| `SESSION_TERMINATION` | Laufende Sitzung beenden | `PAM` |

Eine **Eigenschaft** hat keinen eigenen Aufruf. Sie wird für die Klasse und die Operationen nachgewiesen, deren Wirkung
sie begrenzt. Eine verlangte Fähigkeit, die im Profil für Klasse und Operation fehlt, ist `CAPABILITY_NOT_DECLARED`; ist
sie deklariert, aber ohne zählenden Nachweis, ist sie `CAPABILITY_NOT_EVIDENCED`. Keine Fähigkeit ersetzt eine andere.

`CREDENTIAL_RELEASE` hat keinen eigenen Aufruf, weil der Wert aus dem Credential-Speicher kommt. Ihre Operation heißt
`RELEASE`; der Nachweis belegt, dass die Anmeldung mit dem Wert nur den Zugang des genannten Kontos gibt.

### SPEC-004 — Adapterfreigabe

```text
AdapterApproval {
  approvalId: UUID, connectorId: Text, connectorVersion: Text, origin: Text, artifactDigest: Text, approvedBy: Text, at: Instant,
  confirmedBy: Text?, withdrawnAt: Instant?
}
```

- Der Betreiber führt sie in der Adapterquelle (`SPEC-024`). `approvedBy` und `confirmedBy` sind dort geführte
  Personenkennungen, keine Principals eines Mandanten.
- `approvalId` wird nie wiederverwendet. `origin` nennt die Bezugsquelle des Artefakts, `artifactDigest` seinen SHA-256.
  Die Bezugsquelle übergibt der Consumer aus seinem Build.
- PAM misst den Prüfwert beim Start selbst an der Artefaktdatei, die der Consumer mit dem Adapter nennt, ohne Code
  daraus auszuführen. Nach der Zulassung und vor dem Erzeugen bestimmt PAM, aus welcher Datei die Einstiegsklassen
  geladen werden, ohne sie zu initialisieren. Ist es nicht genau diese, erzeugt PAM den Adapter nicht
  (`PAM_ADAPTER_NOT_APPROVED`). Die BLF erhält als `create` die Funktion von PAM, die diese Prüfung einschließt. Nach
  dem Erzeugen prüft PAM zusätzlich, dass das Objekt zu einer dieser Klassen gehört und aus dieser Datei stammt; sonst
  ruft es ihn nicht auf (`PAM_ADAPTER_NOT_APPROVED`). Ist keine eigene Artefaktdatei bestimmbar, etwa in einem
  zusammengefassten Archiv, ist der Adapter `PAM_ADAPTER_NOT_APPROVED`.
- Gültig ist eine Freigabe ohne `withdrawnAt`, deren Kennung, Version, Herkunft und Prüfwert mit dem eingebundenen
  Adapter übereinstimmen. War für diese Kennung und Version schon eine Freigabe zurückgenommen, gilt eine neue nur mit
  `confirmedBy` einer anderen Person als `approvedBy`.
- Die Freigabe belegt Vertrauen in den Code. Sie ersetzt weder den Lauf des Testkits noch einen Nachweis nach
  `SPEC-006`.

**Grenze:** Die Messung erkennt ein ausgetauschtes Adapterartefakt und eine zweite Fassung seiner Einstiegsklassen. Was
die Funktion des Consumers selbst ausführt, verantwortet der Consumer. Die Messung erfasst weder die Herkunft weiterer
Klassen noch dessen Abhängigkeiten noch eine Änderung nach dem Start oder an PAM selbst; den Schutz der Auslieferung
verantwortet der Betreiber.

### SPEC-005 — Zielinstanz, Adapterinstanz und Zugangsdaten

```text
PamTargetSystem { targetSystemId: Text, endpoint: Text, environment: Map<Text, EnvironmentReading> }
AdapterInstance {
  tenantId: TenantId, adapterInstanceId: Text, connectorId: Text, targetSystemId: Text, endpoint: Text,
  configurations: Map<Text, Bytes>, currentDigest: Text, suspended: Boolean,
  environment: Map<Text, EnvironmentReading>, bindingReadings: List<BindingReading>,
  transportViews: List<TransportView>
}
SecretAssignment {
  tenantId: TenantId, adapterInstanceId: Text, secrets: SecretRef, probeSecrets: SecretRef, revision: Long,
  sshEndpoints: List<SshEndpoint>
}
EnvironmentReading { values: Map<Text, Text>, readAt: Instant }
BindingReading { bindingId: Text, readable: Boolean, code: ErrorCode?, readAt: Instant }
TransportView {
  bindingId: Text, rsaMinBits: Int, certPkcs1: ALLOW | DENY, revocationCheck: REQUIRE | OFF, trustAnchors: Set<Text>?,
  sshAlgorithms: Set<Text>, sshPasswordLogin: Boolean, sshKeys: Set<Text>,
  blfSshTrust: Text?, recordedAt: Instant
}
InstanceView {
  tenantId: TenantId, adapterInstanceId: Text, endpoint: Text, configuration: Map<Text, TypedValue>,
  timeouts: ConnectorTimeouts, transport: TransportSecurity, ssh: SshSecurity
}
AdapterConnection {
  connectorId: Text, timeouts: ConnectorTimeouts, bindingTimeouts: List<BindingTimeouts>,
  trustAnchors: List<X509Certificate>?, bindingTransport: List<BindingTransport>
}
ConfigurationView { adapterInstanceId: Text, configDigest: Text, content: Bytes }
AdapterInstanceLookup {
  configuration(tenantId: TenantId, bindingId: Text, configDigest: Text): ConfigurationView?
}
```

- `endpoint` ist normalisiert wie in `open-iam:SPEC-675` Nr. 3 a). Zwei Zielinstanzen mit demselben oder einem bekannten
  gleichbedeutenden Endpunkt sind unzulässig.
- **Unveränderlich** nach dem Anlegen sind `endpoint` sowie Mandant, Adapter und Zielinstanz einer Adapterinstanz. Die
  Adapterinstanz hält den `endpoint` ihrer Zielinstanz fest. Nach jedem Start vergleicht PAM ihn vor der ersten Lesung
  mit dem der übergebenen Zielinstanz. Weicht er ab oder fehlt die Zielinstanz, liest PAM nicht und setzt die
  Freigabesperre `PAM_INSTANCE_MISMATCH`; Entzüge der BLF laufen am freigegebenen Endpunkt weiter. Ein anderer Endpunkt
  ist eine andere Zielinstanz und verlangt eine neue Adapterinstanz und eine neue Bindung.
- `environment` hält die letzte Lesung: an der Zielinstanz je Adapterkennung die Merkmale der Reichweite `TARGET`, an
  der Adapterinstanz je Fassung der Konfiguration die der Reichweite `INSTANCE`. `bindingReadings` hält je Bindung
  Gelingen, Code und Zeitpunkt der letzten Lesung mit ihrer Einstellung; danach richtet sich, ob ihre Lesung fehlt oder
  zu alt ist.
- `configurations` hält jede Fassung der Konfiguration als unveränderliche Bytes: ein JSON-Objekt aus Namen und Werten
  in der kanonischen Form nach RFC 8785 in UTF-8. Ihr Prüfwert (`configDigest`) ist der SHA-256 über genau diese Bytes
  als 64 Hexadezimalzeichen in Kleinschreibung. Mit BLF-Anteil ist er der `configurationDigest` der Bindung
  (`open-iam:SPEC-675` Nr. 3 b)), auch bei einer Konfiguration ohne Einstellungen. Eine Änderung legt eine neue Fassung
  an; `currentDigest` nennt die neueste. Die Zuordnung der Zugangsdaten geht in den Prüfwert nicht ein.
- **Aufbewahrung:** Eine Fassung bleibt erhalten, solange sie die neueste ist oder eine nicht stillgelegte Bindung, eine
  in der BLF vorgelegte Fassung, ein offener Freigabeantrag, ein offener Vorgang, eine offene Schreibsperre oder eine
  aufbewahrte Sicherung sie nennt oder solange `restoreMark` an einer Bindung der Adapterinstanz steht. Wie lange
  Sicherungen aufbewahrt werden, gibt der Betreiber an; ohne Angabe löscht PAM keine Fassung.
- **Nachweise der BLF** hält der Betreiber mindestens so lange vor wie die Fassung. Einen Nachweis `PTC-CT-08` hält er
  länger vor: solange eine aufbewahrte Sicherung oder ein Kennzeichen nach einem Restore einen Stand nennt, von dem aus
  sein früherer Stand über solche Nachweise erreichbar ist, auch über schon gelöschte Zwischenstände
  (`open-iam:SPEC-675` Nr. 3 b)).
- **Prüfung im Adapter:** Der Connector berechnet den Prüfwert beim Laden aus `content` neu. Weicht er von
  `configDigest` ab, fehlt die Fassung oder ist sie nicht erreichbar, greift er nicht auf das Ziel zu; mit BLF-Anteil
  ist das Ergebnis `CONNECTOR_CONFIGURATION_INVALID` (`open-iam:SPEC-678` Nr. 1).
- Eine Konfiguration enthält weder Secrets noch Zieladresse, Verwaltungsumfang, Klassen oder Operationen.
- Einstellungen mit `IDENTIFYING` liegen fest, sobald eine Bindung der Adapterinstanz freigegeben ist. Ein anderer Wert
  verlangt eine neue Adapterinstanz und eine Ablösung (LH-FA-18.b).
- **Zugangsdaten** ordnet allein der Betreiber zu. Wer eine Bindung oder Adapterinstanz vorlegt oder ändert, kann sie
  nicht wählen. Eine Referenz steht in keinem Audit-Ereignis, Fehler oder Telemetriesignal.
  - `SecretAssignment` gilt für die Umgebungs- und die Vorschauabfrage und den Weg `PAM`. `revision` steigt mit jedem
    Wechsel einer Referenz, nicht mit einem neuen Wert hinter derselben Referenz.
  - Für den BLF-Anteil übergibt der Betreiber je Bindung zusätzlich eine Zuordnung `DOMAIN_TARGET` (`open-iam:SPEC-357`
    Nr. 2 b)) mit der Fachdomäne `pam`, `adapterType` gleich der Adapterkennung und `endpoints` samt `endpoint` der
    Zielinstanz. PAM kennt davon nur die Zugangskennung `accessId` und den Prüfwert `peerTrust.ssh` aus `binding`.
  - Alle Bindungen einer Adapterinstanz mit BLF-Anteil haben dieselbe `accessId`, Bindungen verschiedener
    Adapterinstanzen verschiedene; sonst gibt PAM weder frei noch bestätigt es (`PAM_INSTANCE_MISMATCH`).
  - PAM liest `accessId` und die Befunde der BLF zur Bindung mit jeder Umgebungsabfrage. Weicht `accessId` oder
    `revision` vom freigegebenen Stand ab, trägt die Bindung `ADAPTER_INSTANCE_CHANGED`; Nachweise zählen weiter. Fehlt
    die Zuordnung, trägt sie `BINDING_VIOLATION`, bis derselbe Zugang wieder zugeordnet ist, etwa nach einem Restore.
    Solange warten auch Entzüge; PAM führt sie als verbleibende Exposition und eskaliert sie.
  - **Grenze:** Wer in der BLF zugeordnet hat, erfährt PAM nicht. Ein Freigabeantrag weist eine neue oder geänderte
    Zuordnung deshalb als Unterschied mit unbekannter Person aus. Bis zur nächsten Lesung arbeitet die BLF schon mit dem
    neuen Zugang.
- **Zeitgrenzen** gibt der Betreiber je Adapter in der Komposition an (`AdapterConnection`); `ConnectorTimeouts` und
  `BindingTimeouts` sind Typen der BLF (`open-iam:SPEC-678` Nr. 1). `connect` begrenzt den Verbindungsaufbau, `request`
  den Aufruf danach, beides je Aufruf an das Ziel; ein Aufruf des Adapters mit mehreren solchen darf länger dauern.
  `timeouts` ist immer anzugeben und gilt für jede Bindung ohne Eintrag in `bindingTimeouts`, auch für eine später
  angelegte. Eine Änderung wirkt erst nach einem Neustart. Die Werte gehen in keinen Prüfwert ein; Nachweise zählen nach
  einer Änderung weiter.
  - **Eine Quelle:** PAM gibt die Werte unverändert mit dem Connector an die BLF weiter (`ConnectorBinding`) und
    verwendet dieselben für seine eigenen Aufrufe. Der Connector liest sie in jedem Aufruf aus `TargetSession.timeouts`,
    der übrige Adapter aus `InstanceView.timeouts`. Kein Adapter baut einen Wert fest ein oder merkt sich einen aus
    einem früheren Aufruf.
  - **Eigene Aufrufe von PAM:** Die Umgebungsabfrage gilt der Adapterinstanz und erhält je Wert den größten ihrer nicht
    stillgelegten Bindungen, ohne eine solche `timeouts`. Jeder andere Aufruf erhält die Werte seiner Bindung. Läuft
    eine Grenze ab, gilt der Ausgang, der mit dem empfangenen Teil schon feststeht. Sonst ist ein schreibender Aufruf
    `UNKNOWN`, sobald etwas davon gesendet sein kann, sonst `NOT_SENT`; ein lesender ist nicht lesbar, `check` meldet
    `UNDETERMINED`. Bei `change` und `invalidate` gilt zusätzlich `deadline`.
  - **Senden nur innerhalb der Grenze:** Ein schreibender Zielaufruf des Connectors beginnt und endet, bevor seit dem
    `beforeWrite` davor `connect` und `request` zusammen vergangen sind. Jedes erneute Senden braucht ein eigenes
    `beforeWrite`; eine selbsttätige Wiederholung im Zielclient ist abgeschaltet, und nach dem Ende von `apply` geht
    nichts mehr hinaus (`open-iam:SPEC-678` Nr. 1). Auf dem Weg `PAM` gilt dafür `deadline`; der Adapter misst die Zeit
    bis dahin ab dem Beginn des Aufrufs mit einer Uhr, die weder verstellt wird noch mit dem Prozess stehen bleibt; auch
    dort wiederholt der Zielclient nicht selbsttätig, und nach der Rückkehr des Aufrufs sendet der Adapter nichts mehr.
  - **Adapter kehrt nicht zurück:** Weder die BLF noch PAM bricht ihn ab. In der BLF warten jüngere Aufträge der
    Ressource, auch Entzüge, bis die Lease abläuft (`open-iam:SPEC-678` Nr. 1); PAM führt sie so lange als verbleibende
    Exposition. Ein eigener Schreibaufruf gilt nach `deadline` zuzüglich `connect` und `request` als `UNKNOWN`; für
    `check` gilt dieselbe Zeit, danach ist es `UNDETERMINED`. Jeder andere Leseaufruf liefert kein Ergebnis mehr, sobald
    seit seinem Beginn `maxEnvironmentAge` (`SPEC-018`) verstrichen ist, und eine späte Antwort wertet PAM nicht.
    **Grenze:** Sendet ein Adapter vertragswidrig noch nach dem Ende seiner Frist, hält ihn keine Sperre auf; ebenso,
    wenn Prozess oder Maschine zwischen Prüfung und Senden stillstehen. Stellt er so einen schon entzogenen Zugang
    wieder her, bleibt der Entzug in der BLF `VERIFIED`; das zeigt erst ein Bestandslauf oder ein erneutes Lesen. Einen
    Hinweis gibt die BLF mit jeder verlorenen Lease (`blf.provisioning.lease.lost`, `open-iam:SPEC-1008`): Der Betreiber
    überwacht den Zähler. Nennt der Logeintrag zur Rückkehr des Aufrufs `SENT_POSSIBLE` oder fehlt er
    (`open-iam:SPEC-119` Nr. 3), veranlasst er sofort einen Bestandslauf für die Bindung, zu der PAM den genannten
    Auftrag führt; wer ihn starten darf, ändert sich dadurch nicht.
  - **Prüfung beim Start:** Jeder Wert ist größer als null, und beide zusammen sind kleiner als die Lease der BLF
    (`open-iam:SPEC-164`); sonst startet die Anwendung nicht (`INSTALLATION_CONFIGURATION_INVALID`). Zwei Einträge
    derselben Bindung mit verschiedenen Werten sind `CONNECTOR_CONFIGURATION_INVALID`. Für einen Adapter ohne Connector
    prüft PAM dasselbe mit denselben Codes. Die Werte eines abgewiesenen Adapters (LH-FA-18.a, Schritt 2) prüft es
    ebenso, meldet einen Fehler aber nur; die Installation startet.
  - **Nachweis:** Der Connector besteht `PTC-CT-28`, auch mit zwei Sessions und verschiedenen Werten. Fehlt der Nachweis
    für eine Operation, gilt sie in der BLF als nicht nachgewiesen, fehlt er für `read`, jede Operation der Klasse, auch
    jeder Entzug (`unprovenOperations`). Ein Teil, den es am Ziel nicht gibt, zählt nur mit angegebenem Grund als
    bestanden. Verlangt eine neue BLF-Version mehr Teile, übergibt der Betreiber die neuen Nachweise mit ihr; sonst
    laufen auch Entzüge nicht. Für die Umgebungsabfrage, die Vorschauabfrage und die Verträge des Wegs `PAM` prüft das
    Testkit von PAM dieselben Fälle.
- **Transportabsicherung:** Jede Verbindung eines Adapters zum Ziel ist über TLS (`open-iam:SPEC-267`) oder SSH
  (`open-iam:SPEC-1005`) gesichert, oder es entsteht keine (LH-QA-03). `BindingTransport`, `TransportSecurity`,
  `SshSecurity` und `SshEndpoint` sind Typen der BLF. Verfahren, Zertifikats- und Schlüsselprüfung legt sie fest; PAM
  bietet dafür keine eigene Einstellung an.
  - **Eine Quelle:** Der Betreiber nennt in `AdapterConnection` Vertrauensanker und je Bindung Anker und Abweichungen.
    PAM gibt sie unverändert an die BLF weiter (`ConnectorBinding`) und erzeugt aus denselben über
    `TransportSecurityFactory` `transport` und `ssh` für seine eigenen Aufrufe. Je Wert gilt der Eintrag der Bindung,
    sonst der globale, sonst die Voreinstellung; Anker sind die der Bindung, sonst die des Adapters, sonst die der
    Plattform. Die globalen Werte nimmt PAM aus dem Bericht der Initialisierung der BLF (`tlsDeviations` mit dem
    Geltungsbereich `global`), den die Komposition ihm nach jedem Start übergibt. Ein Wert, der darin fehlt, ist die
    Voreinstellung der eingebundenen BLF-Version (`open-iam:SPEC-276`, `open-iam:SPEC-277`, `open-iam:SPEC-293`). Vor
    der Übergabe legt PAM keine Bindung an, beginnt keinen eigenen Aufruf an ein Ziel und meldet, dass der Bericht
    fehlt.
  - **Adapter:** Er baut jede Verbindung allein mit der Einstellung des laufenden Aufrufs auf, der Connector mit der aus
    `TargetSession`, der übrige Adapter mit der aus `InstanceView`. Er lockert sie nicht, nutzt keine andere Quelle für
    Schlüssel und verwendet eine Verbindung nie für eine andere Bindung oder eine andere Einstellung. Zugangsdaten
    sendet er erst nach bestandener Prüfung.
  - **Eigene Aufrufe von PAM:** Jeder Aufruf für eine Bindung erhält deren Einstellung. Die Umgebungsabfrage läuft je
    verschiedener Einstellung der nicht stillgelegten Bindungen einer Adapterinstanz einmal, ohne eine solche Bindung
    mit den Werten des Adapters; Gelingen, Scheitern und Zeitpunkt gelten allein für die Bindungen mit dieser
    Einstellung (`bindingReadings`). Ein abweichendes Merkmal wirkt dagegen nach seiner Reichweite, und die Ursache
    `TARGET` für die ganze Zielinstanz.
  - **Scheitert die Absicherung,** gilt der Ausgang, der schon feststeht. Sonst ist ein lesender Aufruf nicht lesbar,
    `check` meldet `UNDETERMINED`, und ein schreibender ist `NOT_SENT`, je mit `TRANSPORT_NOT_SECURED`, außer etwas vom
    Schreibaufruf kann schon gesendet sein: Dann ist er `UNKNOWN`, etwa wenn die Prüfung erst beim erneuten
    Schlüsselaustausch über SSH scheitert. Lässt sich eine Referenz oder der Stand der hinterlegten Schlüssel nicht
    lesen, ist das ein vorübergehender Fehler mit eigenem Code, nie `TRANSPORT_NOT_SECURED`.
  - **SSH:** Der Betreiber hinterlegt je Gegenstelle Schlüssel oder ausstellende Stellen, für die BLF in der Zuordnung
    `DOMAIN_TARGET` (`endpoints[].ssh`), für PAM gleichlautend in `sshEndpoints`. Eine Gegenstelle ohne Eintrag ist über
    SSH nicht erreichbar. PAM liest den Stand bei jeder Frage neu; eine Änderung wirkt auf jede danach aufgebaute
    Verbindung, ohne neue Freigabe, und erhöht `revision` nicht. Keinen erhaltenen Schlüssel hinterlegt PAM selbst.
    - **Prüfung der Übergabe** wie in `open-iam:SPEC-357` Nr. 2 b): Ein leerer oder nicht lesbarer Eintrag, eine
      unzulässige Art, ein privater Schlüssel und widersprechende Einträge derselben Gegenstelle machen die ganze
      Übergabe ungültig (`OPERATOR_BINDING_INVALID`). Die vorige gilt weiter, PAM speichert nichts davon, und der Fehler
      nennt keinen Teil des Eintrags. Jede Änderung auditiert PAM mit Gegenstelle und Fingerabdruck der Schlüssel.
    - **Nach einem Restore** entfallen die Einträge in jedem wiederhergestellten Mandanten je `restoreId` einmal, damit
      kein entfernter Schlüssel zurückkehrt. Sie gelten erst, wenn der Betreiber sie wieder übergibt.
    - **Verschiedene Angaben:** Wartet ein Auftrag der BLF auf die Transportabsicherung, während die eigene Lesung
      derselben Bindung gelingt, oder umgekehrt, meldet PAM dem Betreiber, dass beide Angaben voneinander abweichen
      können. **Grenze:** Hat er einen Schlüssel nur in PAM entfernt, erkennt PAM nicht, dass die BLF ihn weiter
      annimmt. Hat er ihn nur in der BLF entfernt, meldet PAM allein, dass sich deren Einträge geändert haben
      („Lockerung melden“).
  - **Prüfung beim Start:** Ungültige Werte, eine leere Ankerliste, eine Abweichung ohne gültige Begründung und
    verschiedene Einträge derselben Bindung sind `TRANSPORT_CONFIGURATION_INVALID`; die Anwendung startet nicht, auch
    wenn die Bindung noch nicht besteht. Für einen Adapter ohne Connector prüft PAM dasselbe mit demselben Code; für
    einen abgewiesenen Adapter gilt dasselbe wie bei den Zeitgrenzen.
  - **Abweichungen** entscheidet allein der Betreiber in der Komposition, nie eine Person zur Laufzeit. Die BLF
    auditiert und berichtet sie (`SECURITY_POLICY_RELAXED`, `tlsDeviations`, `sshDeviations`); für einen Adapter ohne
    Connector schreibt PAM das Ereignis je Bindung, bevor es dessen Einstellung verwendet. PAM zeigt sie beiden Personen
    eines Freigabeantrags. Zum Inhalt des Antrags gehören sie nicht und gehen in keinen Prüfwert ein.
  - **Lockerung melden:** `transportViews` hält je nicht stillgelegter Bindung die zuletzt wirksame Einstellung, Anker
    und SSH-Schlüssel als Fingerabdruck, diese mit Gegenstelle und der Angabe, ob Schlüssel oder ausstellende Stelle.
    PAM vergleicht sie nach jedem Start, sobald der Bericht der Initialisierung vorliegt, und bei jeder Übergabe von
    `sshEndpoints` mit den neuen Werten. Ist eine Bindung dadurch lockerer abgesichert, meldet PAM es sofort jeder
    Person, die sie freigeben darf (`BINDING_APPROVE`), und auditiert es. Der Betrieb läuft weiter, und eine Bestätigung
    ist nicht nötig.
    - **Lockerer** ist: eine kleinere `rsaMinBits`, `ALLOW` statt `DENY`, `OFF` statt `REQUIRE`, ein neuer Anker, der
      Trust Store der Plattform statt eigener Anker (`trustAnchors` leer), ein neues Verfahren oder die Anmeldung mit
      Passwort über SSH und ein neuer SSH-Schlüssel oder eine neue ausstellende Stelle. Das gilt auch, wenn sich ein
      globaler Wert oder eine Voreinstellung der BLF geändert hat.
    - **Inhalt:** Bindung, alter und neuer Wert, bei Ankern der Fingerabdruck, bei SSH-Einträgen Fingerabdruck,
      Gegenstelle und Art (Schlüssel oder ausstellende Stelle), bei einer Abweichung ihre Begründung. Neue Werte, die
      nicht lockern, hält PAM ohne Meldung fest, außer bei `blfSshTrust`.
    - **Reihenfolge:** PAM hält den neuen Stand in derselben Transaktion fest, in der es die Meldung dauerhaft vormerkt;
      ein Absturz verliert sie deshalb nicht. Diese Transaktion sperrt den Stand der Bindung und liest ihn erst dann,
      damit mehrere Instanzen dieselbe Lockerung nur einmal melden. Den ersten Stand hält PAM in der Transaktion fest,
      in der es die Bindung anlegt; ihn zeigt der Freigabeantrag. Eine Nachfolgerin wird mit der abgelösten Bindung
      verglichen, sobald sie vorgelegt ist.
    - **Adapter nicht eingebunden oder abgewiesen:** Der Stand seiner Bindungen bleibt stehen. PAM vergleicht erst, wenn
      er wieder eingebunden ist.
    - **Nach einem Restore** entfallen die SSH-Schlüssel und `blfSshTrust` auch in `transportViews`. Bei der erneuten
      Übergabe gelten deshalb alle als neu; PAM meldet sie je Adapterinstanz zusammengefasst und nennt den Restore als
      Anlass. So fällt auch ein Schlüssel auf, der vorher schon entfernt war.
    - **SSH-Schlüssel der BLF:** `blfSshTrust` ist der zuletzt gelesene Wert von `peerTrust.ssh` (`open-iam:SPEC-675`
      Nr. 5). Er ändert sich mit jedem Schlüssel und jeder ausstellenden Stelle in der Zuordnung der BLF. PAM liest ihn
      nach jedem Start, nach jeder Übergabe von `sshEndpoints` und mit jeder Umgebungsabfrage. Einen geänderten Wert
      meldet es auf demselben Weg, auch wenn er leer geworden ist. Die Meldung nennt die Bindung und dass sich die
      Einträge der BLF geändert haben; welche und ob es eine Lockerung ist, zeigt der Wert nicht, und der Betreiber
      klärt es. Stellt PAM in derselben Transaktion auch eine Lockerung nach `sshEndpoints` fest, ist es eine Meldung.
      - PAM liest `peerTrust.ssh` erst, nachdem es den Stand der Bindung gesperrt hat, damit ein veralteter Wert keine
        zweite Meldung auslöst.
      - Ist `accessId` leer, die Lesung gescheitert oder die Bindung in der BLF `RETIRED`, vergleicht PAM nicht und
        behält den letzten Wert. Zweimal leer ist keine Änderung.
      - **Erster Wert:** Solange die Bindung noch nie freigegeben war, hält PAM ihn ohne Meldung fest; danach meldet es
        ihn, wenn er nicht leer ist. Bei einer noch nicht freigegebenen Nachfolgerin vergleicht PAM ihn stattdessen mit
        dem letzten der abgelösten Bindung und meldet einen Unterschied; ist für diese keiner festgehalten, etwa nach
        einem Restore, meldet PAM ihn, wenn er nicht leer ist. Vergleichbar sind beide, weil der Prüfwert die
        `bindingId` nicht enthält.
      - **Nach einem Restore** entfällt der Wert wie die SSH-Schlüssel. Der nächste gelesene ist wieder ein erster; bei
        einer schon freigegebenen Bindung meldet PAM ihn mit dem Restore als Anlass.
    - **Grenze:** Eine Änderung allein in der BLF bemerkt PAM erst mit der nächsten Umgebungsabfrage. Ist sie vorher
      zurückgenommen, sieht PAM sie nicht; die BLF auditiert beide Übergaben (`OPERATOR_BINDING_CHANGE`). Auch ein
      geänderter Inhalt des Trust Store der Plattform bleibt unbemerkt. `peerTrust.tls` verwendet PAM nicht, weil es die
      Anker selbst übergibt.
  - **Nachweis:** Ein Connector mit TLS besteht `PTC-CT-29`, einer mit SSH `PTC-CT-30`. Fehlt der bestandene Fall für
    eine Art der Verbindung, die der Adapter nutzt, besteht die Bindung die Eignungsprüfung nicht
    (`CAPABILITY_NOT_EVIDENCED`). Für die Umgebungsabfrage, die Vorschauabfrage und die Verträge des Wegs `PAM` prüft
    das Testkit von PAM dieselben Fälle.
- `probeSecrets` bezeichnet rein lesende Zugangsdaten für die Umgebungs- und die Vorschauabfrage und für `identify`
  (`SPEC-043`). PAM löst sie für den laufenden Aufruf des Adapters auf und reicht den Wert nur durch (`SPEC-043`); die
  BLF kennt sie nicht. Alle Bindungen einer Adapterinstanz teilen sich deren Zugangsdaten. Keine zwei Adapterinstanzen
  verwenden dieselbe `SecretRef`, auch nicht in der BLF, und `secrets` und `probeSecrets` sind verschieden.
- Die Referenzen der `TargetSession` löst der Connector über einen eigenen `SecretProvider` auf, den ihm der Betreiber
  beim Erzeugen gibt. Der Betreiber beschränkt ihn auf die Referenzen, die er den Bindungen dieses Adapters zugeordnet
  hat; PAM kann das nicht prüfen. Maßgeblich ist die Zuordnung zum Zeitpunkt der Auflösung, auch für später angelegte
  Bindungen und geänderte Referenzen. Diese Werte laufen nicht über PAM. Der `SecretProvider`, den PAM übergibt
  (`SPEC-043`), löst sie nicht auf.
- PAM übergibt jedem Adapter beim Erzeugen ein eigenes `AdapterInstanceLookup`. Es antwortet allein für nicht
  stillgelegte Bindungen dieses Adapters, liefert genau die Fassung, deren Prüfwert der Connector nennt, sofern sie zur
  Adapterinstanz der Bindung gehört, und nie eine `SecretRef`. Den Prüfwert nimmt der Connector aus der Bindung der
  `TargetSession`; die BLF gibt ihm allein den freigegebenen. Zieladresse und Verwaltungsumfang erhält der Connector
  allein aus der `TargetSession`; `InstanceView` übergibt PAM nur der Umgebungsabfrage, der Vorschauabfrage und den
  Verträgen des Wegs `PAM`; die Vorschauabfrage erhält die freigegebene Fassung der Konfiguration. Die
  Schreibzugangsdaten erhält der Connector allein über die `TargetSession` der BLF, also erst nach der Freigabe.

### SPEC-006 — Zielbindung und Nachweis

```text
PamBinding {
  tenantId: TenantId, bindingId: Text, adapterInstanceId: Text, scope: BindingScope, coordinationRef: Text,
  classes: List<ResourceClass>, removeSurplus: Boolean, required: Set<CapabilityUse>, blfBacked: Boolean,
  replaces: BindingSuccession?, state: PROPOSED | ACTIVE | BLOCKED | RETIRED, approvedVersion: Text?,
  approvedArtifactDigest: Text?,
  approvedEnvironment: Map<Text, Text>?, approvedConfigDigest: Text?, approvedSecretRevision: Long?,
  approvedAccessId: UUID?, evidence: List<Evidence>, approvedEvidence: Set<Text>,
  approvedRequestId: Text?, restoreMark: Boolean, hiddenObjectsPossible: Text?, blockReason: BlockReason?, holds: Set<Hold>, version: Long
}
CapabilityUse { capability: Capability, class: Text, operation: Text }
NoAccessEffect {
  class: Text, element: PRESENCE | MEMBERS | FIELD, field: Text?,
  effect: ADDITION | REMOVAL | ORDER | LIMIT
}
Evidence {
  evidenceId: Text, subject: CapabilityUse | NoAccessEffect, connectorId: Text, connectorVersion: Text, targetSystemId: Text,
  targetEnvironment: Map<Text, Text>, configDigest: Text, scope: BindingScope, source: Text,
  submittedBy: PrincipalRef, issuedAt: Instant, validUntil: Instant
}
Hold { code: ErrorCode, since: Instant, sourceRef: UUID? }
ProcessFinding { processId: UUID, connectorId: Text, code: ErrorCode, renewedAt: Instant }
BlockReason {
  code: ErrorCode, since: Instant, blockedBy: PrincipalRef?, resolvedBy: PrincipalRef?, resolvedAt: Instant?,
  resolutionEvidence: Text?
}
```

- `BindingScope`, `ResourceClass` und `BindingSuccession` sind die der BLF (`open-iam:SPEC-675` Nr. 1 und 3); ein
  Bereich besteht dort aus einem oder mehreren Teilen. `bindingId` hat deren Form und ist je Mandant über alle
  Fachdomänen eindeutig.
- `coordinationRef` ist Pflicht und je Verwaltungsbereich eindeutig. Der Name allein weist keine Koordination nach.
- `removeSurplus` erlaubt PAM, Zusätzliches im verwalteten Umfang ohne Einzelentscheidung zu entfernen (LH-FA-18.a,
  „Abweichungen“).
- `replaces` nennt bei einer Nachfolge die abgelöste Bindung (LH-FA-18.b). `RETIRED` ist endgültig: Die Bindung bleibt
  lesbar, schreibt nicht und trägt keine Freigabesperre.
- Bei `blfBacked = false` führt die BLF den Bereich als Zielbindung ohne Klassen (LH-FA-18.a, Schritt 4). Die Bindung
  ist nur nutzbar, wenn sie dort und in PAM `ACTIVE` ist.
- Bei `blfBacked = true` ist der Zustand des BLF-`TargetBinding` maßgeblich. `state` und `approvedVersion` halten dann
  den Stand der letzten Antwort der BLF. Dieses `approvedVersion` ist die freigegebene `connectorVersion`; das
  gleichnamige Feld in `binding` der BLF nennt dagegen den Revisionsstand der zuletzt freigegebenen Vorlage (LH-FA-18.a,
  Schritt 6); weist die BLF eine Operation wegen der Bindung ab, gilt deren Befund.
- Eine Freigabesperre gilt, solange `holds` nicht leer ist. `sourceRef` ist bei `PAM_ADAPTER_BLOCKED` die `blockId`, bei
  `PAM_ADAPTER_NOT_APPROVED` nach einer Rücknahme die `approvalId` der zurückgenommenen Freigabe, sonst leer. Je
  `sourceRef` gibt es einen eigenen Eintrag.
- `restoreMark` bildet das Kennzeichen der BLF nach einem Restore ab (`open-iam:SPEC-675` Nr. 3 b)), das `binding` nicht
  zeigt. PAM setzt es bei jedem angegebenen Restore an jeder nicht stillgelegten Bindung mit BLF-Anteil, unabhängig
  davon, ob sie wartet. Es endet allein:
  - mit einer Freigabe, die `NO_HIDDEN_OBJECTS` bestätigt und deren vorgelegte Fassung in Adapterkennung,
    Adapterversion, `configurationDigest` und `confirmationMaxAge` der geltenden gleicht, bei einer nie freigegebenen
    Bindung ohne `replaces` mit der ersten Freigabe;
  - wenn die BLF nach einer Vorlage mit unverändertem Inhalt keine vorgelegte Fassung führt, denn dann besteht ihr
    Kennzeichen nicht mehr.

  Bei einer Nachfolge übernimmt die neue Bindung `restoreMark` der alten.
- `hiddenObjectsPossible` sagt, dass im Ziel Objekte bestehen können, die der geltende Stand nicht findet. PAM setzt es
  mit einem Eintrag `EVIDENCE_LOST`, `RECORD_LOST` oder `NO_COMPARER` (`SPEC-052`) auf dessen `restoreId`; steht es
  schon, bleibt der frühere Wert. Ging es mit einem Restore verloren, setzt der Vergleich es mit `restoredHidden`
  wieder; dieser Wert gilt dann als der frühere und ersetzt einen, den `NO_COMPARER` gesetzt hat. Leer heißt, es steht
  nicht. Eine Nachfolge übernimmt es, ein weiterer Restore beendet es nicht. Es endet mit einem freigegebenen Antrag,
  der `NO_HIDDEN_OBJECTS` oder `INVENTORY_CLEARED` bestätigt, oder mit einem späteren Vergleich `COMPLETE` zu dem
  Restore, den es nennt. Bestehende Expositionen beendet das nicht.
- `blockReason` hält den Grund für `BLOCKED` samt Behebung; mit `resolvedAt` sind `resolvedBy` und `resolutionEvidence`
  Pflicht. Eine Adaptersperre steht nicht darin; sie sperrt über `holds`.
- `NoAccessEffect` weist je Klasse und Element nach, dass eine Änderung keinen Zugang herstellt oder erweitert:
  - `ADDITION`: Nur damit darf `presenceGrants`, `membersGrant` oder `grants` `false` sein.
  - `REMOVAL`: Nur damit darf `absenceGrants` `false`, `memberRemovalGrants` oder `removalGrants` `NEVER` sein. Außer
    für Begrenzungsfelder ist er Bedingung der Vorlage (LH-FA-18.a, Schritt 4).
  - `ORDER`: Nur damit darf `narrowToWide` Werte ordnen.
  - `LIMIT`: Die Werte des Felds geben selbst niemandem Zugang, sie beschränken ihn nur. Nur damit ist es ein
    Begrenzungsfeld.
- `approvedArtifactDigest` ist der Prüfwert des Artefakts (`SPEC-004`) bei der letzten Freigabe oder Bestätigung.
- `approvedRequestId` nennt den zuletzt freigegebenen Antrag (`SPEC-034`), `approvedEvidence` die Nachweise, die er
  nennt. Nach der ersten Freigabe ändern sich `required` und `removeSurplus` allein durch einen freigegebenen Antrag der
  Art `APPROVAL`; bis dahin stehen die neuen Werte nur in ihm.
- Ein Nachweis ist nach der Vorlage unveränderlich; eine Berichtigung ist ein neuer Nachweis mit eigener `evidenceId`.
- Ein Nachweis zählt nur, wenn alle Bedingungen gelten:
  - Er steht in `approvedEvidence`. Bei der Prüfung eines Freigabeantrags zählen stattdessen genau die Nachweise, die er
    nennt, vor dem Antrag die dafür ausgewählten; für einen begonnenen Vorgang zählen die, die beim Beginn freigegeben
    waren, für `CHECK` und `INVALIDATE` eines Credential-Wechsels, für `FIND` und `REVOKE` einer Lease (LH-FA-06.a) und
    für `OBSERVE`, `WITHDRAW` und `TERMINATE` einer Sitzung (LH-FA-08.a) auch die jetzt freigegebenen mit der jetzt
    freigegebenen Fassung (LH-FA-07.a);
  - `connectorId` und `connectorVersion` sind textgleich mit dem eingebundenen Adapter;
  - `targetSystemId` und `scope` sind gleich denen der Adapterinstanz und der Bindung, `configDigest` ist gleich
    `approvedConfigDigest`, bei Freigabe oder Übernahme gleich der dabei geprüften Fassung und für einen begonnenen
    Vorgang gleich der, unter der er begann, außer in der Ausnahme oben;
  - `targetEnvironment` ist gleich der eben gelesenen Umgebung beider Reichweiten;
  - `validUntil` liegt in der Zukunft, und seit `issuedAt` ist höchstens `maxEvidenceAge` vergangen. Übersteigt die
    Zeitabweichung `maxClockSkew` oder ist sie nicht bestimmbar, zählt kein Nachweis (LH-QA-05).
- Fehlen Betriebsgrenzen oder ist die Zeit unklar, entsteht allein `OPERATING_LIMITS_MISSING` oder
  `CLOCK_SKEW_EXCEEDED`, nicht `CAPABILITY_NOT_EVIDENCED`. Ein Nachweis, der nur deshalb nicht zählt, trägt weiter
  Entzüge.
- `source` nennt den Testlauf oder das Nachweisdokument. Ein Lauf gegen ein simuliertes Ziel ist kein Nachweis für eine
  produktive Bindung (LH-QA-08).

### SPEC-018 — Betriebsgrenzen

Legt der Betreiber je Komposition fest (LH-QA-10). Das Framework setzt keine Vorgabewerte ein.

```text
OperatingLimits {
  maxRevocationTime: Duration, maxEscalationTime: Duration, maxClockSkew: Duration, maxEvidenceAge: Duration,
  maxEnvironmentAge: Duration, evidenceRetention: Duration, evidenceCheckInterval: Duration,
  maxRecoveryLogDelay: Duration, maxBackupAge: Duration,
  maxInventoryAge: Duration, maxAcceptance: Duration,
  maxStartDelay: Duration, maxResponseTime: Duration, maxOutage: Duration,
  loadProfile: LoadProfile
}
LoadProfile { bindings: Int, activeGrants: Int, simultaneousExpiries: Int, operationsPerMinute: Int }
```

Jeder Wert ist positiv. Fehlt einer oder ist er nicht positiv, gibt PAM keine Bindung und keinen Grant frei; für
bestehende Bindungen gilt die Freigabesperre `OPERATING_LIMITS_MISSING`.

Was `maxStartDelay`, `maxResponseTime`, `maxOutage` und `loadProfile` messen und was bei einer Überschreitung gilt, sagt
LH-QA-10.a. `maxStartDelay` ist kleiner als `maxRevocationTime`; andernfalls sind die Betriebsgrenzen ungültig
(`OPERATING_LIMITS_MISSING`).

`evidenceCheckInterval` berücksichtigt, dass jede Prüfung die ganze Kette des Mandanten liest, weil die BLF keinen
Filter anbietet (`open-iam:SPEC-481` Nr. 2).

### SPEC-024 — Adapterquelle und Adaptersperre

```text
AdapterRegistry { read(connectorId: Text): AdapterRecord }
AdapterRecord { approvals: List<AdapterApproval>, blocks: List<AdapterBlock> }
AdapterBlock {
  blockId: UUID, connectorId: Text, blockedBy: Text, since: Instant,
  resolvedBy: Text?, resolvedAt: Instant?, releasedBy: Text?, releasedAt: Instant?
}
```

`AdapterRegistry` setzt der Betreiber über die einbettende Anwendung um, genau einmal je Komposition; fehlt die
Umsetzung, ist die Komposition nicht betriebsbereit (`PORT_NOT_CONFIGURED`). Sie liest die Quelle bei jeder Frage neu
und gibt keine frühere Antwort zurück.

- **Pflichten der Quelle** (`open-iam:SPEC-202` Nr. 6): Sie führt je Sperre eine nie wiederverwendete Kennung, Person,
  Grund und Zeitpunkt, je Aufhebung beide Personen, Beleg und Zeitpunkte, ebenso jede Freigabe und Rücknahme mit Person
  und Zeitpunkt. Einträge werden nie entfernt und Rücknahmen und Sperren nie zurückgeändert; beendet wird eine Sperre
  allein durch die Aufhebung. Sie schützt das gegen unbemerkte Änderung und Löschung, bewahrt es so lange auf wie das
  Audit und wird nicht zusammen mit der Datenhaltung zurückgesetzt. Grund und Beleg gibt sie nicht an PAM.
- **Offen** ist eine Sperre, bis `resolvedBy` und `releasedBy` gesetzt sind und verschiedene Personen nennen. Sie gilt
  für alle Versionen des Adapters. Eine Aufhebung beendet allein die Sperre mit derselben `blockId`.
- **Antwort:** PAM bildet daraus für seine eigenen Aufrufe und für `ConnectorAdmission` dieselbe Entscheidung:

| Stand der Quelle | Antwort | Code in PAM |
|---|---|---|
| Mindestens eine offene Sperre, auch eine verschwundene | `DENIED` mit der `blockId` der ältesten offenen als `lockId` | `PAM_ADAPTER_BLOCKED` |
| Keine offene Sperre, keine gültige Freigabe (`SPEC-004`) | `DENIED` ohne `lockId` | `PAM_ADAPTER_NOT_APPROVED` |
| Keine Antwort nach 3 Sekunden, Fehler oder unvollständiger Datensatz | `UNAVAILABLE` | `PAM_ADMISSION_UNAVAILABLE` |
| Keine offene Sperre, gültige Freigabe | `ADMITTED` | — |

- **Verschwundener Eintrag:** Antwortet die Quelle, fehlt ihr aber eine Sperre oder für die eingebundene Version eine
  Rücknahme, die PAM als nicht beendet kennt, oder erscheint eine zurückgenommene Freigabe wieder ohne `withdrawnAt`,
  ist die Antwort `DENIED`, bei einer Sperre mit deren `lockId`, und PAM meldet es dem Betreiber. Das endet erst, wenn
  der Eintrag wieder da und durch zwei Personen beendet ist. PAM kennt, was der Prozess gelesen hat und was die
  Freigabesperren mit `sourceRef` nennen; diese liest jeder Prozess in jedem aktiven Mandanten, bevor er zum ersten Mal
  `ADMITTED` antwortet, und danach mit der Frage je Minute. Bis alle gelesen sind, antwortet er `UNAVAILABLE`; ist ein
  Mandant nicht lesbar, meldet PAM ihn dem Betreiber. Eine Freigabesperre wegen einer Rücknahme endet auch, wenn eine
  andere, gültig freigegebene Version eingebunden ist. **Grenze:** Einen Eintrag, der verschwindet, bevor ein Prozess
  ihn gelesen hat oder ohne dass ein aktiver Mandant eine Bindung des Adapters hat, erkennt PAM nach einem Neustart
  nicht; dort schützt allein die Pflicht der Quelle.
- PAM antwortet nach 3 Sekunden auch, wenn die Abfrage noch läuft; ihre späte Antwort bleibt ohne Wirkung. Die BLF
  wartet 5 Sekunden, so hält eine hängende Abfrage für einen Adapter keinen anderen auf.
- Ein leerer Datensatz ist eine Antwort: Der Adapter ist nicht freigegeben. Fehlt ihm dabei ein bekannter Eintrag, gilt
  „Verschwundener Eintrag“. Eine andere als die eingebundene Adapterversion oder Kennung ist nie `ADMITTED`.
- `outageLimit` übergibt der Betreiber einmal; PAM gibt ihn mit `AdmissionBinding` an die BLF und wendet ihn auf seine
  eigenen Aufrufe an, je Prozess gemessen ab dem Beginn der letzten Frage mit `ADMITTED`.
- PAM fragt außerdem mindestens einmal je Minute, um Freigabesperren ohne anstehenden Aufruf zu setzen und zu beenden.
  `PAM_ADMISSION_UNAVAILABLE` setzt es dabei erst, wenn zwei Fragen nacheinander ohne Antwort bleiben, damit ein
  einzelner Aussetzer keine Entzugsvorgabe auslöst; eine Freigabe weist PAM schon nach der ersten ab.
  `PAM_ADMISSION_UNAVAILABLE`, `PAM_ADAPTER_UNUSABLE` und eine gescheiterte Prüfung der Klassenherkunft (`SPEC-004`)
  stellt jeder Prozess für sich fest. Er hält sie in jedem Mandanten mit betroffenen Bindungen als `ProcessFinding`
  (`SPEC-006`) mit einer bei seinem Start vergebenen `processId` fest und erneuert sie mit jeder Frage je Minute; nur er
  selbst nimmt sie zurück. Ein Befund, der fünf Minuten nicht erneuert ist, gilt als der eines beendeten Prozesses und
  entfällt. Die Freigabesperre endet, wenn kein Prozess mehr einen meldet. Dabei auditiert jeder Mandant mit betroffenen
  Bindungen Beginn und Ende unter der technischen Identität mit `blockId`, ohne Personenkennung.
- Personenkennungen verwendet PAM allein für den Vergleich; es speichert und zeigt sie nicht.

### SPEC-030 — Abweichung

```text
DriftRecord {
  tenantId: TenantId, bindingId: Text, resourceId: UUID, drift: Drift, reportedAt: Instant,
  observation: Text?, observedAt: Instant?, affectedGrants: Set<Text>,
  decision: DriftChoice?, decidedBy: PrincipalRef?, decidedAt: Instant?, usedAt: Instant?, closedAt: Instant?
}
DriftChoice = REMOVE_SURPLUS | END_MISSING | RESET_VALUE | RECREATE
```

- `Drift` ist der Typ der BLF (`open-iam:SPEC-679` Nr. 1). Je Ressource ist höchstens ein Eintrag offen. Nach
  `REMOVE_SURPLUS` und `END_MISSING` ist eine weitere Entscheidung zulässig; das Audit hält jede.
- `observation` hält, was die Person im Ziel festgestellt hat, und ist mit `observedAt` Pflicht für jede Entscheidung.
  `affectedGrants` nennt bei `END_MISSING` die Grants, deren Zugang fehlt.
- Nach „Mit Rest stilllegen“ (LH-FA-18.b) liest niemand mehr; ein offener Eintrag endet dann mit „Fehlen im Ziel
  feststellen“ (LH-FA-18.a).
- Namen von Mitgliedern und `observation` zeigt PAM allein der Person, die entscheiden darf. Sie stehen in keinem
  Audit-Ereignis, Fehler, Log, Trace und Metrikwert.

### SPEC-034 — Freigabeantrag

```text
ApprovalRequest {
  tenantId: TenantId, requestId: Text, bindingId: Text, kind: APPROVAL | CONFIRMATION | CONFIGURATION,
  restoreId: Text?,
  content: ApprovalContent, requestedBy: ActingPerson, requestedAt: Instant,
  addedRemovals: List<Text>, successionAccounts: Map<Text, Text>?, endedGrants: Set<UUID>,
  state: OPEN | EXECUTING | APPROVED | REJECTED | WITHDRAWN | SUPERSEDED | STALE, decidedBy: ActingPerson?, decidedAt: Instant?
}
ActingPerson { principal: PrincipalRef, personId: Text, representedPersonId: Text? }
ApprovalContent {
  scope: BindingScope, coordinationRef: Text, classes: List<ResourceClass>, removeSurplus: Boolean,
  required: Set<CapabilityUse>, replaces: BindingSuccession?, succession: SuccessionNames?, blfVersion: Long?, unguardedClasses: List<Text>,
  initialSecretClasses: List<Text>, unprovenOperations: List<ClassOperations>,
  confirmationMaxAge: Duration?,
  restoreConfirmation: NONE | NO_HIDDEN_OBJECTS | INVENTORY_CLEARED | STATES_COVERED, restoreInventory: UUID?,
  unmanagedOwn: List<ResourceRef>, unmanagedHidden: Int?,
  changeInventory: UUID?, openRemovals: List<Text>,
  adapterInstanceId: Text, targetSystemId: Text, endpoint: Text,
  connectorId: Text, connectorVersion: Text, artifactDigest: Text, origin: Text,
  configDigest: Text, secretRevision: Long, accessId: UUID?,
  environment: Map<Text, Text>, evidence: Set<Text>, resolutions: List<Resolution>, endsHolds: Set<ErrorCode>,
  adapterAccount: AccountReach?, blfAccount: UNDETERMINED | null
}
AccountReach = WITHIN | WIDER { rights: Set<Text> } | UNDETERMINED
Resolution {
  subject: BINDING | INSTANCE, bindingId: Text, resolvedBy: PrincipalRef, resolvedAt: Instant, resolutionEvidence: Text
}
```

- Welche Werte eine Freigabe übernimmt, bestimmt `kind`. Was die Art nicht übernimmt, bleibt beim nächsten Antrag als
  Unterschied sichtbar:

| Art | Übernimmt | Beendet |
|---|---|---|
| `APPROVAL` | den ganzen Inhalt | Sperrgründe in `endsHolds` außer `BINDING_RETIRING` |
| `CONFIRMATION` | Umgebung, `adapterAccount`, Zugangsdaten, Artefakt und Nachweise | Sperrgründe in `endsHolds` |
| `CONFIGURATION` | Fassung der Konfiguration, Umgebung, `adapterAccount`, Nachweise, `unguardedClasses`, `initialSecretClasses` und `unprovenOperations` | keinen |

- `blfAccount` steht bei einer Bindung mit BLF-Anteil und ist immer `UNDETERMINED`: Der Connector schreibt mit
  Zugangsdaten, die PAM nicht erhält (`SPEC-005`). PAM zeigt beiden Personen, dass es die Rechte dieses Kontos nicht
  feststellen kann, auch wenn `adapterAccount` `WITHIN` ist.
- `adapterAccount` steht bei einer Bindung mit einer Fähigkeit auf dem Weg `PAM` und sagt, ob die Rechte des Kontos, mit
  dem der Adapter dort arbeitet, im Bereich und Umfang der Bindung bleiben. PAM fragt es mit `OWN_ACCOUNT` (`SPEC-123`)
  je Klasse der Bindung: `WIDER` mit allen genannten Rechten, wenn eine Klasse es ergibt, sonst `UNDETERMINED`, wenn
  eine es ergibt oder nicht abfragbar ist, sonst `WITHIN`. PAM liest neu, wenn es die Umgebung liest. Weicht das
  Ergebnis vom freigegebenen ab, meldet und eskaliert PAM das; es ist kein Merkmal der Zielumgebung, berührt keinen
  Nachweis und setzt keinen Sperrgrund.
- `blfVersion` ist der Revisionsstand der Fassung, die PAM vor dem Stellen in der BLF vorgelegt hat (LH-FA-18.a, Schritt
  6), `unguardedClasses`, `initialSecretClasses` und `unprovenOperations` sind deren Listen; `ClassOperations` ist der
  Typ der BLF. Führt die BLF keine vorgelegte Fassung, ist dort nichts freizugeben, und alle vier Angaben sind leer.
  Eine Fassung, die dem Antrag nicht entspricht, macht ihn hinfällig. `CONFIRMATION` legt in der BLF nicht vor.
- `confirmationMaxAge` ist bei `APPROVAL` mit BLF-Anteil gleich `maxEnvironmentAge` bei der Vorlage, bei `CONFIGURATION`
  der geltende Wert der BLF-Bindung.
- `restoreConfirmation` hält, was beide Personen nach einem Restore bestätigen; PAM zeigt ihnen die Bedeutung an:
  - `NO_HIDDEN_OBJECTS`: Im Ziel besteht kein Objekt, das unter einem anderen Stand von Adapter oder Konfiguration
    angelegt wurde und das der freizugebende nicht findet. Pflicht bei jedem Antrag der Art `APPROVAL` mit vorgelegter
    Fassung, solange `restoreMark` steht. Ausgenommen ist eine schon freigegebene Bindung oder eine Nachfolge, bei der
    Fassung der Konfiguration, Adapterkennung oder Adapterversion wechselt; ihre Freigabe beendet das Kennzeichen der
    BLF nicht. Vor einem solchen Wechsel ist die Angabe in jeder Antragsart zulässig, wenn „Restore“ Nr. 4 (LH-FA-18.a)
    sie zulässt. Solange `hiddenObjectsPossible` steht, sind sie und `INVENTORY_CLEARED` auch ohne vorgelegte Fassung
    zulässig, unabhängig davon, ob `restoreMark` noch steht.
  - `INVENTORY_CLEARED`: Der Bestandslauf in `restoreInventory` begann nach dem Restore und ist vollständig, keine
    Abweichung und kein mehrdeutiger Befund aus ihm ist offen, und jedes gemeldete fremde Objekt gehört nicht zu PAM
    oder ist im Ziel bereinigt. PAM zeigt beiden Personen dazu das Ergebnis des Laufs, jedes Objekt mit eigenem
    Kennzeichen, das die BLF nicht führt (`unmanagedOwn`), und die Zahl der übrigen (`unmanagedHidden`); welche das
    sind, stellen sie im Ziel fest. Beide Angaben liest PAM unmittelbar nach dem Ende jedes vollständigen Bestandslaufs
    aus `findings` (`open-iam:SPEC-679` Nr. 1) und hält sie mit der `runId` selbst fest, solange `restoreMark` oder
    `hiddenObjectsPossible` steht oder ein Wechsel nach dem Restore noch zu bestätigen ist; der Antrag übernimmt sie von
    dort. Die BLF löscht ihre Liste nämlich mit jedem Start, der den Restore angibt. Fehlen die Angaben, ist ein neuer
    Lauf nötig. **Grenze:** Weil jede Bindung eine `coordinationRef` trägt, kann ein genanntes Objekt zu einer anderen
    Bindung von PAM gehören, und die BLF räumt es nicht auf; das geschieht im Ziel.
  - `STATES_COVERED`: Für jeden Stand, den die BLF nach dem Restore festhält, liegt der bestandene Fall `PTC-CT-08` zum
    freizugebenden Stand vor. Welche Stände das sind, nennt der Logeintrag der BLF bei der Initialisierung
    (`open-iam:SPEC-675` Nr. 3 b)). Solange `hiddenObjectsPossible` an der Bindung steht, sowie nach dessen Ende durch
    `NO_HIDDEN_OBJECTS` und nach einem Vergleich `MARK_UNDETERMINED`, jeweils bis zu einem freigegebenen Antrag mit
    `INVENTORY_CLEARED`, nimmt PAM diese Angabe nicht an, weil dort ein unbekannter Stand fehlen kann. Bei einer
    Nachfolge zählen dafür auch die Anträge und Vergleiche der abgelösten Bindungen.
- `succession` steht nur bei einer Nachfolge: `SuccessionNames { rights: List<RightSuccession>, accounts: Map<Text,
  Text> }` mit `RightSuccession { class: Text, from: Text, to: Set<Text> }` ordnet die Rechtenamen und Kontokennungen
  der alten Bindung denen der neuen zu (LH-FA-05.a); `class` ist die der alten.
  - **Rechte:** Erfasst sind die Namen in `conveys` der übersetzten Abbildungen und der nicht beendeten Grants. Fehlt
    eine Zuordnung oder kennt der neue Adapter den Namen nicht (`known`, `SPEC-123`), bleibt der Name unverändert, und
    PAM zeigt das. Nur wenn eine solche Abbildung oder ein solcher Grant `RIGHTS_BOUNDED` verlangt, ist die Nachfolge
    dann nicht freigebbar, bis die Abbildung zurückgezogen und der Grant beendet ist.
  - **Konten:** Erfasst sind die Konten nicht beendeter Grants. Endet einer oder ändert sich eine Zuordnung bis zur
    Freigabe, bleibt der Antrag gültig. PAM liest unmittelbar vorher neu, zeigt der freigebenden Person jede Abweichung
    und jeden Grant, der dadurch endet, und hält beides mit der Entscheidung in `successionAccounts` und `endedGrants`
    fest. Der Übergang nutzt allein diese Angaben, auch wenn er nach einem Absturz nachgeholt wird; ein Grant, der
    danach endet, bleibt beendet.
  - **Mitglieder:** Die neue Kennung gilt für `SPEC-122` und `SPEC-123`. Das Mitglied, unter dem ein Bedarf das Konto
    nennt (`member`, `SPEC-090`), bleibt bei einer Nachfolge gleich; das belegt `PTC-CT-08`.
- `changeInventory` und `openRemovals` füllt PAM, wenn `configDigest`, `secretRevision`, `accessId` oder
  `connectorVersion` vom freigegebenen Stand der Bindung abweicht, und bei jeder Nachfolge; sonst sind beide leer.
  `changeInventory` ist der letzte vollständige Bestandslauf unter dem freigegebenen Stand, bei einer Nachfolge dem der
  abgelösten Bindung; ohne einen solchen ist es leer, und PAM zeigt das an. `openRemovals` nennt bei der Nachfolge eines
  dauerhaft gesperrten oder nicht mehr freigegebenen Adapters auch jeden offenen Vorgang des Wegs `PAM` (LH-FA-18.b) und
  immer jeden Entzug der Bindung, bei einer Nachfolge der abgelösten, der beim Stellen nicht bestätigt ist, auch
  verworfene. PAM zeigt beiden Personen den Zeitpunkt des Laufs, seine mehrdeutigen Befunde und die Entzüge. Ändert sich
  die Menge der offenen Entzüge bis zur Freigabe, bleibt der Antrag gültig, denn unter einer Versionssperre laufen sie
  erst nach ihr weiter. PAM zeigt der freigebenden Person unmittelbar vor der Entscheidung die hinzugekommenen, hebt
  solche in `QUARANTINED` und mit unbekanntem Ausgang hervor und hält sie mit der Freigabe in `addedRemovals` fest; sie
  bestätigt diese allein.
- `restoreId` ist die des letzten für diesen Mandanten erfassten Restores beim Stellen (`lastRestoreId`), ohne einen
  solchen leer (`open-iam:SPEC-446` Nr. 7 e)). Weicht sie vor der Freigabe ab, ist der Antrag hinfällig.
- `configDigest` ist bei `CONFIRMATION` gleich `approvedConfigDigest`, sonst der Prüfwert der geprüften Fassung. Die
  Nachweise des Antrags gehören zu dieser Fassung.
- `endsHolds` füllt PAM bei `APPROVAL` und `CONFIRMATION` mit allen bestehenden Sperrgründen, die mit Bestätigung enden.
  `BINDING_RETIRING` nennt es nur, wenn eine `CONFIRMATION` ausdrücklich den Abbruch der Ablösung oder der Stilllegung
  mit Rest bestätigen soll. Bei `CONFIGURATION` ist es leer. Tritt vor der Freigabe ein weiterer solcher Sperrgrund
  hinzu, ist der Antrag hinfällig.
- `resolutions` nennt jede Behebung einer Sperre der Bindung oder der Adapterinstanz seit der letzten Freigabe der
  Bindung, ohne eine solche jede bisherige. Bei einer Nachfolge nennt sie außerdem jede Behebung an der abgelösten
  Bindung und ihrer Adapterinstanz seit deren letzter Freigabe; `bindingId` sagt, zu welcher der beiden sie gehört. Das
  Aufheben von `suspended` zählt dazu. Eine Adaptersperre gehört nicht dazu; PAM zeigt beiden Personen daneben Kennung,
  Beginn und Ende jeder Adaptersperre seit der letzten Freigabe. PAM füllt die Liste selbst; eine neue Sperre macht den
  Antrag hinfällig.
- Ein Antrag enthält weder Secret noch `SecretRef`. Zugangsdaten nennt er allein über `secretRevision` und `accessId`;
  PAM zeigt, dass sie gewechselt haben, nicht die Referenz.
- Wer einen Unterschied eingebracht hat, entnimmt PAM dem Audit. Diese Angabe dient der Anzeige und entscheidet nicht,
  wer freigeben darf.
- `FOUR_EYES_VIOLATION` gilt, sobald `personId` oder `representedPersonId` der einen Seite mit einer der beiden Angaben
  der anderen übereinstimmt.
- Offen im Sinne dieser Spezifikation ist ein Antrag in `OPEN` oder `EXECUTING`. `requestId` hat die Form einer
  `commandId` nach `open-iam:SPEC-443` Nr. 1.
- Die antragstellende Person kann einen Antrag in `OPEN` zurückziehen. Ein durch eine spätere Vorlage oder einen neuen
  Antrag ersetzter ist `SUPERSEDED`. Nur `OPEN` ist freigebbar. `EXECUTING` gilt zwischen der Entscheidung und dem
  Ergebnis der BLF; lehnt sie schon den ersten Aufruf eindeutig ab, ist der Antrag wieder `OPEN` und verlangt eine neue
  Entscheidung. Jeder andere Zustand ist endgültig, außer dass ein verspätet wirkender Aufruf `STALE` zu `APPROVED`
  macht.

### SPEC-039 — Feststellung des Fehlens

```text
AbsenceStatement {
  tenantId: TenantId, purpose: BLF_CONFIRMATION | EXPOSURE_END | PROCESS_ENDED | PROCESS_ABANDONED |
    EFFECT_CONFIRMED, exposures: List<Text>, resource: ResourceRef?,
  desiredVersion: Long?, bindingVersion: Long?, accessId: UUID?, commandId: UUID?,
  statedBy: ActingPerson, statedAt: Instant, declaredNotBenefiting: Boolean, declaredNotUser: Boolean,
  outcome: PENDING | RECORDED | REJECTED | REFUTED
}
```

- Je Person entsteht eine eigene Feststellung. `exposures` nennt die verbleibenden Expositionen, die sie betrifft. Die
  zweite zählt nur mit demselben `purpose` und denselben `exposures` wie die erste und wenn beide Personen „Fehlen im
  Ziel feststellen“ (LH-FA-18.a) erfüllen. Das prüft PAM selbst: Eine Begünstigung kennt die BLF nicht, und zwei
  Principals desselben Menschen erkennt sie nur bei eingebundener Identitätsverwaltung und Zuordnung beider
  (`open-iam:SPEC-675` Nr. 5).
- `declaredNotBenefiting` ist wahr, wenn die Person nach einem Restore ohne Angabe der Begünstigten oder bei nicht
  lesbarer Zuordnung eines Workloads („Zuordnung nicht lesbar“, LH-FA-18.a) erklärt hat, nicht begünstigt zu sein; sonst
  prüft PAM es selbst. Hat die Person sich nach einem Restore an derselben Bindung für begünstigt erklärt
  (`ComparisonDecline`, `SPEC-052`), zeigt PAM das beiden Personen und verlangt die Erklärung ausdrücklich für den
  Zugang, um den es geht.
- **`BLF_CONFIRMATION`** steht für `confirmAbsence`. Ressource, Versionen, Zugangskennung und `commandId` sind Pflicht.
  Nennt `binding` keine Zugangskennung, nimmt PAM keine Feststellung an und nennt das als Hindernis. PAM hält sie mit
  `PENDING` fest, bevor es die BLF aufruft; bleibt die Antwort aus, wiederholt es den Aufruf mit derselben `commandId`
  (`open-iam:SPEC-443` Nr. 4). Die zweite zählt nur, wenn `desiredVersion`, `bindingVersion` und `accessId` die der
  ersten sind. Je Ressource führt PAM diese Aufrufe nacheinander aus und liest vorher `absenceStatedBy`. Nennt die BLF
  dort eine Person, deren Feststellung in PAM nicht mehr zählt, etwa weil sie inzwischen begünstigt ist, hält PAM die
  nächste zulässige Feststellung nur bei sich als erste fest und ruft die BLF erst mit der darauf folgenden einer
  anderen zulässigen Person auf. Ist die von der BLF genannte Person selbst eine der beiden, ruft PAM unter der
  Identität der anderen auf. So stehen hinter jedem `true` zwei zulässige Feststellungen in PAM. Antwortet die BLF bei
  der zweiten mit `false`, weil ihre erste entfallen ist, gilt diese als neue erste, und es fehlt noch eine.
- **`EXPOSURE_END`** steht für die Fälle ohne Aufruf der BLF, auch für Vorgänge des Wegs `PAM`. Bei ungeklärtem Aufruf
  nimmt PAM sie nicht an (LH-FA-18.a, „Fehlen im Ziel feststellen“). `resource` ist nur gesetzt, wenn es eine gibt;
  Versionen, Zugangskennung und `commandId` bleiben leer. Sie ist mit dem Festhalten `RECORDED`. Kommt zwischen beiden
  Feststellungen ein neuer Entzug oder Zugang an der Ressource hinzu, beginnt es neu. Eine Feststellung zu Überlebendem
  (LH-FA-10.a) zählt erst, wenn das Ende des Rechts oder der Wechsel des Credentials belegt ist, aus dem es entstand;
  ist kein Wechsel möglich, umfasst sie beides und ist sofort zulässig. Bei einer Voraussetzung außerhalb von PAM
  (LH-FA-19.a) nennt `exposures` die `needId` (`SPEC-130`), und ein ungeklärter Aufruf der Quelle hindert die
  Feststellung nicht. Bei externer Nutzung nennt `exposures` die `useId` (`SPEC-078`). `declaredNotUser` ist dabei
  Pflicht und wahr, wenn deren `person` fehlt; sonst prüft PAM selbst, dass die feststellende Person nicht diese ist
  (LH-FA-09.a, „Externe Nutzung“).
- **`PROCESS_ENDED`** sagt, dass die in `exposures` genannten Vorgänge des Wegs `PAM` im Ziel nicht mehr wirken können.
  PAM hält sie ohne Aufruf der BLF fest; sie ist sofort `RECORDED` und beendet selbst keine Exposition.
- **`PROCESS_ABANDONED`** gibt die in `exposures` genannten Credential-Wechsel auf, deren Aufrufe nicht mehr wirken
  können (LH-FA-07.a, „Aufgeben“). Sie ist sofort `RECORDED`, beendet keine Exposition und stellt nichts über das Ziel
  fest. Kann noch ein Aufruf wirken, ist sie nur zusammen mit `PROCESS_ENDED` zulässig; dieses allein gibt den Vorgang
  nicht auf.
- **`EFFECT_CONFIRMED`** sagt, dass die in `exposures` genannten Schutzwirkungen einer stillgelegten Bindung im Ziel
  eingetreten sind (LH-FA-18.a, „Eingetretene Schutzwirkung feststellen“). PAM hält sie ohne Aufruf der BLF fest; sie
  ist sofort `RECORDED`, und die zweite beendet allein diese Expositionen. PAM nimmt sie nur für festgehaltene, nicht
  bestätigte Schutzwirkungen an und bei ungeklärtem Aufruf nicht. Kommt zwischen beiden Feststellungen ein neuer Zugang
  oder eine Änderung an der Ressource hinzu, beginnt es neu.
- `REFUTED` setzt PAM an beiden, wenn die BLF die Bestätigung als widerlegt meldet (`ABSENCE_REFUTED`,
  `open-iam:SPEC-679` Nr. 2) oder PAM bei `EXPOSURE_END` den Zugang wieder beobachtet, bei `EFFECT_CONFIRMED` ein Fehlen
  der Wirkung. Bei `PROCESS_ENDED` setzt PAM es, wenn es eine spätere Wirkung des Vorgangs beobachtet; seine Aufrufe
  gelten dann wieder als solche, die noch wirken können. Einen beendeten Vorgang öffnet das nicht wieder (LH-FA-07.a,
  „Aufgeben“). Eine eigene Neuanlage oder neu freigegebene Änderung widerlegt sie nicht. Liegt erst eine Feststellung
  vor, setzt PAM `REFUTED` an dieser.

### SPEC-041 — Bestätigung einer Stilllegung mit Rest

```text
AbandonStatement {
  tenantId: TenantId, bindingId: Text, bindingVersion: Long, restoreId: Text?, digest: Text?, lateEffectsExcluded: Boolean,
  resources: Set<UUID>, exposures: List<Text>, connectorCode: ErrorCode?, connectorReason: Text?, causeCode: Text,
  commandId: UUID?, statedBy: ActingPerson, statedAt: Instant, declaredNotBenefiting: Boolean,
  outcome: PENDING | RECORDED | EFFECTIVE | REJECTED | VOID
}
```

- Je Person entsteht eine eigene Bestätigung (LH-FA-18.b, „Mit Rest stilllegen“). `digest`, `connectorCode` und
  `connectorReason` sind die Angaben aus `bindingRemainder`, die PAM der Person gezeigt hat, `resources` und `exposures`
  der Rest, den sie gesehen hat. PAM zeigt der zweiten die erste.
- Die zweite zählt nur mit denselben Angaben in `bindingVersion`, `restoreId`, `digest`, `lateEffectsExcluded` und
  `exposures` wie die erste und wenn beide Personen dann noch berechtigt und nicht begünstigt sind. Sonst ist die erste
  `VOID`. Dieselbe Person auf beiden Seiten ist `FOUR_EYES_VIOLATION` nach `SPEC-034`, ebenso eine begünstigte. Ändert
  die erste Person nur ihren Wert von `lateEffectsExcluded`, ist das eine neue erste Bestätigung und kein Verstoß.
- PAM hält sie mit `PENDING` fest, bevor es `abandonBinding` aufruft; bleibt die Antwort aus, wiederholt es den Aufruf
  mit derselben `commandId`. `false` macht sie `RECORDED`, `true` beide `EFFECTIVE`, eine Abweisung `REJECTED`.
- PAM führt die Aufrufe je Bindung nacheinander aus und liest vorher `statedBy` aus `bindingRemainder`. Nennt die BLF
  dort eine Person, deren Bestätigung in PAM nicht mehr zählt, hält PAM die nächste zulässige nur bei sich als erste
  fest und ruft die BLF erst mit der einer anderen zulässigen Person auf. Ist die von der BLF genannte Person selbst
  eine der beiden, ruft PAM unter der Identität der anderen auf, weil die BLF jene schon als erste führt. So stehen
  hinter jedem `true` zwei zulässige Bestätigungen in PAM. Antwortet die BLF bei der zweiten mit `false`, gilt diese als
  neue erste.
- Bei einer Bindung ohne BLF-Anteil bleiben `digest`, `connectorCode`, `connectorReason` und `resources` leer;
  `exposures` nennt die offenen Vorgänge. Die erste Bestätigung ist mit dem Festhalten `RECORDED`. Erst mit der zweiten
  ruft PAM `retireBinding` auf; `commandId` steht allein an ihr, und beide sind mit dem Erfolg `EFFECTIVE`.
  `lateEffectsExcluded` ist dort falsch; für ihre Vorgänge gilt `PROCESS_ENDED` (`SPEC-039`).
- Sonst setzt PAM die Bindung erst mit `true` auf `RETIRED`. Nennt die BLF sie nach einem Abbruch schon so, holt PAM es
  nach. Blieb bei einer späteren Bestätigung mit `lateEffectsExcluded` die Antwort aus und nennt `bindingRemainder` den
  Bereich nicht mehr als belegt, sind beide `EFFECTIVE`, wenn das Audit der BLF `LATE_EFFECTS_EXCLUDED` für beide nennt,
  sonst `VOID`, weil die Frist ihn freigegeben hat.

### SPEC-037 — Übernahmeantrag

```text
AdoptionRequest {
  tenantId: TenantId, requestId: Text, resourceId: UUID, restoreId: Text?, content: AdoptionContent,
  requestedBy: ActingPerson, requestedAt: Instant,
  state: OPEN | EXECUTING | ADOPTED | REJECTED | WITHDRAWN | SUPERSEDED | STALE | FAILED,
  decidedBy: ActingPerson?, decidedAt: Instant?, refusedAt: Instant?,
  withdrawnBy: ActingPerson?, withdrawnAt: Instant?
}
AdoptionContent {
  resource: ResourceRef, targetIdentity: Text, bindingVersion: Long, desiredVersion: Long,
  managedFields: List<Text>, managedMembers: Boolean, fieldChanges: List<FieldChange>,
  keptFields: Map<Text, TypedValue>,
  targetMembers: Set<Text>, addedMembers: Set<Text>, removedMembers: Set<Text>, extensionsBlocked: Boolean,
  endsRemovalRelease: Boolean, activeChange: NONE | ENABLE | DISABLE,
  owedRemovals: List<Text>, withheldRemovals: List<Text>, pendingTreatment: NONE | DISABLE | REMOVE,
  onLastDemand: RETAIN | DISABLE | REMOVE, observedAt: Instant, ownershipReleasedBy: ActingPerson?,
  replacementFinding: Text?, replacementFoundAt: Instant?
}
FieldChange { field: Text, current: TypedValue?, desired: TypedValue?, secret: Boolean }
```

- Der Inhalt ist nach dem Stellen unveränderlich. `bindingVersion` und `desiredVersion` sind die Stände, die `binding`
  und `resource` der BLF beim Stellen nennen.
- `managedFields` nennt jedes Feld der Klasse, `managedMembers` ist wahr, wenn die Klasse Mitglieder hat.
- `fieldChanges` nennt jedes Feld, das die Übernahme ändert, auch ein Kennzeichen, das der Zielvertrag für das Eigentum
  verlangt. Bei `secret` bleiben `current` und `desired` leer; PAM zeigt nur, dass der Wert geschrieben wird.
- `keptFields` nennt jedes Feld der Klasse, dessen vorhandener Wert bleibt, mit diesem Wert, bei einem zusammengeführten
  Feld (`UNION`) auch die einzelnen Einträge, die bleiben, während sich andere ändern; PAM zeigt es beiden Personen so
  an. Ein geheimes Feld steht nie darin, und seinen Wert stellt die Übernahme nur her, wenn `fieldChanges` es nennt.
- `targetMembers` ist die vollständige Zielmenge. Ein Mitglied darin, das nicht in `addedMembers` steht, ist schon
  vorhanden und bleibt; PAM zeigt es beiden Personen so an. `extensionsBlocked` sagt, dass die Übernahme allein Entzüge
  und das Kennzeichen umfasst; `addedMembers`, `fieldChanges` und `activeChange` nennen auch dann alle Unterschiede, und
  PAM zeigt die erweiternden als „folgt später“. `endsRemovalRelease` sagt, dass eine geltende Löschfreigabe endet.
- `owedRemovals` nennt jeden noch nicht bestätigten Entzug an der Ressource, auch einen, den die Übernahme nicht mehr
  sichtbar ändert. Die BLF nennt ihn nicht; PAM bildet die Angabe aus seinen eigenen Aufzeichnungen und nimmt keinen
  Antrag an, wenn sie unvollständig sind. `withheldRemovals` nennt davon jeden, den die BLF zurückhält; PAM zeigt ihn
  beiden Personen als „nicht enthalten“. Ebenso nennt `pendingTreatment` das ausstehende Löschen oder Deaktivieren.
  `activeChange` sagt, ob die Übernahme die Ressource aktiviert oder deaktiviert.
- `replacementFinding` hält mit Zeitpunkt, was die Person vor dem Aufgeben über die bisherige Ressource festgestellt
  hat; beide Angaben sind mit `ownershipReleasedBy` Pflicht und werden der freigebenden Person angezeigt.
- `ownershipReleasedBy` nennt die Person, die eine frühere Zuordnung dieser Ressource aufgegeben hat, solange seither
  keine Übernahme gelungen ist. Für `FOUR_EYES_VIOLATION` gilt `SPEC-034`; ausgeschlossen von der Freigabe sind
  `requestedBy`, `ownershipReleasedBy` und jede Person, die an der Ressource begünstigt ist (LH-FA-18.a, „Fehlen im Ziel
  feststellen“).
- Je Ressource ist höchstens ein Antrag in `OPEN` oder `EXECUTING`; ein neuer ersetzt einen in `OPEN` (`SUPERSEDED`).
  Zurückziehen und Hinfälligkeit nach einem Restore folgen `SPEC-034`. Abweichend davon kann einen Übernahmeantrag in
  `OPEN` und, solange PAM zu ihm keinen Auftrag angenommen hat, auch in `EXECUTING` jede Person zurückziehen, die für
  diese Ressource Übernahmen stellen oder freigeben darf, auch eine begünstigte. Eine Person genügt, weil das keinen
  Zugang gibt; PAM hält sie in `withdrawnBy` und den Zeitpunkt in `withdrawnAt` fest. Zu einem zurückgezogenen Antrag
  nimmt PAM keinen Auftrag mehr an. Von Zurückziehen und Annahme eines Auftrags gilt nur, was zuerst festgeschrieben
  ist.
- `refusedAt` hält fest, dass PAM nach einem angenommenen einen weiteren Auftrag abgewiesen hat, weil die Freigabe eine
  seiner Operationen nicht deckt (LH-FA-18.a). Eine Abweisung schon bei der Aufnahme setzt es nicht; dann entsteht gar
  kein Auftrag. PAM setzt es in einer eigenen Transaktion, damit ein Abbruch der Transaktion der BLF es nicht mitnimmt,
  und weist erst danach ab. Eine Abweisung aus anderem Grund, etwa weil noch ein Auftrag derselben Art offen ist, setzt
  es nicht und beendet nichts.
- `EXECUTING` beginnt vor dem ersten Aufruf von `adopt`. Danach ist der Antrag `ADOPTED`, wenn alle seine Aufträge
  verifiziert sind und der Eigentumsnachweis `ADOPTED` besteht. Sonst ist er `FAILED`, wenn einer verworfen oder die
  Sollversion überholt ist und keiner seiner Aufträge mehr offen ist; ein Aufruf mit unbekanntem Ausgang hindert das
  nicht, sperrt aber die Ressource weiter. Hat PAM keinen Auftrag angenommen und ruft es nicht mehr auf oder weist die
  BLF anders als mit `WRITE_LOCKED` ab, ist er `STALE`; ein verspäteter Aufruf legt danach keinen Auftrag mehr an.
- Nach einem Restore ist auch ein Antrag in `EXECUTING` hinfällig (`STALE`), und seine Aufträge schreiben nicht mehr.
  Allein wenn im wiederhergestellten Stand schon alle verifiziert sind und der Eigentumsnachweis besteht, ist er
  `ADOPTED`; dann gehört er zum Abgleich nach „Restore“ (LH-FA-18.a).
- Mitglieder und Werte zeigt PAM allein den Personen, die stellen oder freigeben dürfen. Sie stehen in keinem
  Audit-Ereignis, Fehler, Log, Trace und Metrikwert. Nach dem Ende des Antrags löscht PAM sie nach LH-FA-16.a,
  „Aufbewahren und Löschen“.

### SPEC-052 — Vergleich der Stände nach einem Restore

```text
RestoreComparison {
  tenantId: TenantId, bindingId: Text, restoreId: Text,
  result: COMPLETE | STATES_MISSING | EVIDENCE_LOST | RECORD_LOST | MARK_UNDETERMINED | NO_COMPARER,
  missing: List<BindingStateRef>, successionMissing: Boolean, restoredHidden: Text?, comparedBy: ActingPerson?, comparedAt: Instant, declaredNotBenefiting: Boolean
}
BindingStateRef { connectorId: Text, configDigest: Text }
ComparisonDecline {
  tenantId: TenantId, bindingId: Text, restoreId: Text, declaredBy: ActingPerson, declaredAt: Instant, withdrawnAt: Instant?
}
```

- Jeder Vergleich ist ein eigener Eintrag (LH-FA-18.a, „Restore“, Nr. 1); ein erneuter ersetzt keinen früheren. Es gilt
  der jüngste mit der `restoreId` des letzten Restores; einer zu einem früheren Restore zählt nicht.
- `COMPLETE` heißt, der Logeintrag nennt jeden nach LH-FA-18.a zu vergleichenden Stand, und `successionMissing` ist
  falsch. Wahr ist es, wenn eine Nachfolge Klassennamen oder Schlüssel geändert hat und der Logeintrag das Kennzeichen
  nicht als unbestimmt nennt. `STATES_MISSING` verlangt den Nachweis und einen neuen Vergleich; allein damit ordnet der
  Betreiber nicht zu. `EVIDENCE_LOST` sagt, dass es für mindestens einen Stand in `missing` oder für eine solche
  Nachfolge keinen Nachweis gibt, `RECORD_LOST`, dass die Aufzeichnung fehlt; `missing` ist dann leer.
  `MARK_UNDETERMINED` sagt, dass der Logeintrag das Kennzeichen als unbestimmt nennt.
- `ComparisonDecline` ist die Erklärung einer berechtigten Person, an dieser Bindung begünstigt zu sein und deshalb
  nicht vergleichen zu dürfen. Jede gibt sie nur für sich ab, nicht in Vertretung, und sie gilt allein für diesen
  Restore. Solange sie steht, nimmt PAM von dieser Person keinen Vergleich dieser Bindung an, auch keinen, den eine
  andere in ihrer Vertretung macht. War sie falsch, nimmt die Person sie zurück (`withdrawnAt`); ein schon geschriebenes
  `NO_COMPARER` bleibt.
- `NO_COMPARER` schreibt PAM selbst, sobald jede Person, die dann berechtigt ist, nach den Daten von PAM begünstigt ist
  oder eine geltende `ComparisonDecline` abgegeben hat, auch wenn niemand berechtigt ist, und nur, solange es zu diesem
  Restore keinen Vergleich gibt oder der geltende `STATES_MISSING` ist. Solange es gilt, schreibt PAM kein weiteres.
  Allein bei `NO_COMPARER` ist `comparedBy` leer, ebenso `missing` und `restoredHidden`. Der nachgeholte Vergleich ist
  ein weiterer Eintrag und setzt auch ein verlorenes `hiddenObjectsPossible` wieder.
- `restoredHidden` ist die `restoreId` eines nach der Aufzeichnung wieder gesetzten `hiddenObjectsPossible`, sonst leer.
- `declaredNotBenefiting` hat dieselbe Bedeutung wie in `SPEC-039`. Ein Vergleich durch eine begünstigte Person ist
  `FOUR_EYES_VIOLATION`.

### SPEC-042 — Credential-Speicher

Bindet der Betreiber über die Komposition an den externen Credential-Dienst an, in dem die Werte liegen (LH-FA-07.a).
PAM speichert keinen Wert.

```text
PamCredentialStore {
  prepare(call: StoreCall, profile: Text): StoreResult
  promote(call: StoreCall): StoreResult
  destroy(call: StoreCall): StoreResult
  find(credential: CredentialRef): StoreState
}
StoreCall { operationId: UUID, credential: CredentialRef, generation: Long }
CredentialRef { tenantId: TenantId, credentialId: UUID, storeId: Text }
StoreResult = DONE { ref: SecretRef? } | REJECTED { code: ErrorCode } | UNAVAILABLE { code: ErrorCode }
StoreState = FOUND { generations: List<StoredGeneration> } | ABSENT | UNAVAILABLE { code: ErrorCode }
StoredGeneration { generation: Long, operationId: UUID, state: CANDIDATE | CURRENT | PREVIOUS | DESTROYED, ref: SecretRef? }
```

- `SecretRef` ist der Typ der BLF (`open-iam:SPEC-095` f)). Sie zeigt auf genau eine Generation und steht in keinem
  Audit-Ereignis, Fehler oder Telemetriesignal.
- `prepare` erzeugt den Wert nach `profile`, einer beim Betreiber benannten Vorschrift für Art, Länge und Zeichen, und
  legt ihn als `CANDIDATE` ab. Jeder Aufruf ist wiederholbar: Dieselbe `operationId` mit derselben Generation liefert
  denselben Stand und erzeugt nie einen zweiten Wert.
- `promote` macht die Generation zur geltenden und die bisherige zu `PREVIOUS`, in einem Schritt. Eine niedrigere als
  die geltende ist `REJECTED`; für die schon geltende ist das Ergebnis `DONE`.
- `destroy` vernichtet den Wert; Nummer und Zustand bleiben lesbar. Die geltende Generation ist `REJECTED`, eine schon
  vernichtete `DONE`. PAM verlangt das Vernichten einer geltenden erst, wenn eine andere sie abgelöst hat.
- `find` liefert keinen Wert. Der Speicher wird nicht zusammen mit der Datenhaltung zurückgesetzt; das verantwortet der
  Betreiber. Geschieht es doch, gilt LH-FA-07.a, „Restore“, Nr. 2.
- Der Speicher eines Credentials liegt fest. Einen Umzug in einen anderen beschreibt diese Spezifikation nicht.
- Nur PAM ändert Generationen eines Credentials, das es verwaltet. Eine Abweichung, die PAM über `find` sieht, ist
  `CREDENTIAL_STATE_UNKNOWN`.

### SPEC-043 — Wechselvertrag

Liefert ein Adapter mit `CREDENTIAL_ROTATION`. Jeder schreibende Aufruf ändert höchstens einmal und wird im Adapter
nicht wiederholt.

```text
PamCredentialRotator {
  identify(instance: InstanceView, probeSecrets: SecretRef, class: Text, resourceKey: Text): IdentityResult
  change(call: RotationCall, next: SecretRef): RotationResult
  invalidate(call: RotationCall, next: SecretRef, previous: SecretRef?): RotationResult
  check(call: RotationCall, next: SecretRef, previous: SecretRef?): CheckResult
}
RotationCall {
  operationId: UUID, instance: InstanceView, secrets: SecretRef, class: Text, resourceKey: Text, targetIdentity: Text,
  deadline: Instant
}
IdentityResult = FOUND { targetIdentity: Text } | ABSENT | UNREADABLE { code: ErrorCode }
RotationResult = APPLIED | NOT_SENT { code: ErrorCode } | REJECTED { code: ErrorCode } | UNKNOWN { code: ErrorCode }
CheckResult = CHECKED { next: Validity, previous: Validity, others: NONE | PRESENT | UNDETERMINED, code: ErrorCode? }
            | ACCOUNT_ABSENT
Validity = VALID | INVALID | UNDETERMINED
RotationDecl { class: Text, mode: REPLACES | PARALLEL, lateEffectBound: Duration?, keepsDisabled: Boolean }
```

- `RotationDecl` steht im Profil (`SPEC-001`), je Klasse genau eine. `REPLACES` heißt, das Ziel hält je Konto genau
  einen Wert und ein neuer beendet den alten ohne Nachfrist; `PARALLEL`, mehrere gelten nebeneinander.
- `lateEffectBound` ist die Zeit, nach der ein abgesendeter Aufruf nachweislich nicht mehr wirkt. Die Nachweise für
  `CHANGE` und `INVALIDATE` belegen sie, der für `CHANGE` auch `mode`; ohne sie gilt die Frist als nicht angegeben.
- `keepsDisabled` sagt, dass `change`, bei `PARALLEL` auch `invalidate`, ein deaktiviertes Konto deaktiviert lässt. Die
  Nachweise für diese Operationen belegen es; ohne sie gilt es als falsch.
- `deadline` ist der Zeitpunkt, nach dem der Adapter keinen Schreibaufruf mehr sendet. Prüft PAM ohne offenen Vorgang
  nach, nennt der Aufruf die `operationId` der geprüften Generation und eine `deadline`, die nur für dieses `check`
  gilt.
- Die Operationen der Fähigkeit heißen `IDENTIFY`, `CHANGE`, `CHECK`, `INVALIDATE` und `REPEAT`; `IDENTIFY`, `CHANGE`
  und `CHECK` sind immer nachzuweisen. `REPEAT` belegt, dass ein zweites `change` mit demselben Wert nichts anderes
  bewirkt als das erste.
- `targetIdentity` ist die stabile Kennung des Kontos (`open-iam:SPEC-678` Nr. 2). Der Adapter schreibt nur an ein Konto
  mit genau dieser Kennung; sonst ist das Ergebnis `NOT_SENT` mit `CREDENTIAL_IDENTITY_MISMATCH`. Dasselbe gilt für ein
  Konto, mit dem er selbst arbeitet. `identify` liest die Kennung, ohne zu schreiben; bei mehreren Konten zum Schlüssel
  ist das Ergebnis `UNREADABLE` mit `RESOURCE_IDENTITY_AMBIGUOUS`.
- `NOT_SENT` heißt, dass kein Schreibaufruf an das Ziel ging, etwa weil sich eine Referenz nicht auflösen ließ.
  `REJECTED` verlangt den Nachweis, dass das Ziel durch diesen Aufruf nichts geändert hat. Jeder Zweifel, auch eine
  Zeitüberschreitung nach dem Absenden, ist `UNKNOWN`.
- `invalidate` beendet nie `next`. Ohne `previous` beendet es jedes andere Credential dieser Art. Ein zweiter Aufruf
  bewirkt nichts anderes als der erste; der Nachweis für `INVALIDATE` belegt beides.
- `check` ändert nichts. Der Nachweis belegt, dass eine Prüfung das Konto nicht sperrt und keine Sitzung zurücklässt.
  Kann der Adapter eine Generation nicht ohne dieses Risiko prüfen, ist sie `UNDETERMINED`. `INVALID` verlangt eine
  Antwort des Ziels, die genau dieses Credential ablehnt; ein gesperrtes oder abgelaufenes Konto ist `UNDETERMINED`.
  `ACCOUNT_ABSENT` verlangt, dass das Ziel das Fehlen des Kontos sicher zeigt.
- `others` sagt, ob neben beiden Generationen ein weiteres Credential derselben Art gilt. Bei `PARALLEL` belegt der
  Nachweis für `CHECK`, dass der Adapter das bestimmen kann; `UNDETERMINED` ist dann nur ein vorübergehendes Ergebnis.
  Bei nachgewiesenem `REPLACES` folgt aus `next = VALID`, dass `previous` `INVALID` und `others` `NONE` ist; der Adapter
  prüft die alte Generation dann nicht eigens, weil ein Fehlversuch zur Kontosperre zählen kann.
- PAM übergibt dem Adapter beim Erzeugen einen `SecretProvider` (`open-iam:SPEC-095` f)), der eine Referenz nur auflöst,
  solange ein Aufruf läuft, dem PAM genau sie übergeben hat. Er gilt für alle Aufrufe von PAM, auch mit `probeSecrets`,
  nicht für Aufträge der BLF (`SPEC-005`). PAM reicht den Wert nur durch und speichert, verwendet und protokolliert ihn
  nicht. Bei gleichzeitigen Aufrufen gilt das je Aufruf; eine Referenz gehört immer zu genau einem Mandanten. Der
  Adapter hält einen Wert nur für den einen Aufruf und schreibt ihn in keine Ausgabe.
- Das Testkit prüft mindestens: verspätete Wirkung nach `UNKNOWN`, Abweisung eines wiederholten `change`, Absturz nach
  dem Absenden, falsche Kennung, keine Kontosperre und keine verbleibende Sitzung durch `check`, `invalidate` ohne
  Wirkung auf `next`, kein Senden nach `deadline`, bei `keepsDisabled` ein deaktiviertes Konto, das nach jedem
  Schreibaufruf deaktiviert ist, und ein markiertes Testsecret, das in keiner Ausgabe erscheint.

### SPEC-044 — Wechselregel

```text
RotationPolicy {
  tenantId: TenantId, policyId: UUID, bindingId: Text, class: Text, resourceKeys: Set<Text>?, version: Long,
  storeId: Text, profile: Text, maxAge: Duration?, latestAge: Duration?, maxGrantWait: Duration,
  maxOverlap: Duration, completionTime: Duration, retryInterval: Duration, consumers: List<ConsumerRule>,
  identities: Map<Text, Text>, state: PROPOSED | ACTIVE | RETIRED, decisions: List<PolicyDecision>
}
PolicyDecision {
  kind: APPROVE | RETIRE, version: Long, requestedBy: ActingPerson, requestedAt: Instant, decidedBy: ActingPerson?,
  decidedAt: Instant?
}
ConsumerRule { consumerId: Text, principal: PrincipalRef, onTimeout: INVALIDATE | KEEP_PREVIOUS }
```

- `resourceKeys` leer heißt alle Konten der Klasse in dieser Bindung. Ein Konto erfasst höchstens eine geltende Regel;
  eine zweite weist PAM bei der Freigabe ab. Ein vorhandenes Konto an einer Bindung ohne BLF-Anteil steht einzeln darin.
- `identities` nennt je Konto, das die Freigabe neu aufnimmt, die beim Vorlegen gelesene Kennung. Sie steht in keinem
  Audit-Ereignis.
- `maxAge` ist das Alter, mit dem ein Wechsel fällig wird, `latestAge` das, mit dem er nicht länger auf laufende Grants
  wartet. Beide sind gesetzt oder keiner; `latestAge` ist nicht kleiner als `maxAge`. Ohne sie gibt es keinen fälligen
  Wechsel.
- `maxGrantWait` ist die Zeit, die ein Wechsel nach dem Ende eines Grants auf andere gültige Grants wartet, die den Wert
  verwenden oder deren Empfänger ihn kennen kann; 0 heißt, er unterbricht sie sofort. Wer freigibt, bekommt diese Folge
  angezeigt.
- `retryInterval` ist der Abstand, in dem PAM einen offenen Vorgang prüft und einen nicht gesendeten Aufruf wiederholt.
  Er ist positiv und höchstens ein Viertel des kleineren Werts aus `completionTime` und `maxRevocationTime`
  (`SPEC-018`), damit vor Ablauf der Frist mehrere Versuche möglich sind; sonst weist PAM die Regel ab. Verkürzt der
  Betreiber `maxRevocationTime` später, gilt im Betrieb höchstens ein Viertel des neuen Werts.
- Bei `PARALLEL` ohne zählenden Nachweis für `CHECK`, der `others` belegt (`SPEC-043`), weist PAM die Freigabe mit
  `CAPABILITY_NOT_EVIDENCED` ab.
- Bei `REPLACES` ist `maxOverlap` 0, und `KEEP_PREVIOUS` ist unzulässig, denn das Ziel beendet die alte Generation
  sofort. Wer die Regel freigibt, bekommt angezeigt, dass jeder Verbraucher bis zu seiner Umstellung unterbrochen ist.
- Passt die Regel nach einem Wechsel der Adapterversion nicht mehr zu `mode`, beginnt unter ihr nur noch ein Wechsel mit
  `COMPROMISE`; PAM meldet das, bis eine passende Fassung freigegeben ist.
- `principal` ist die Identität, unter der allein der Verbraucher bestätigen darf.
- Eine Änderung ist eine neue `version` und verlangt eine neue Freigabe; bis dahin gilt die bisherige. `storeId` ändert
  sich dabei nicht. Das Framework setzt keine Vorgabewerte ein.

### SPEC-045 — Wechselvorgang

```text
RotationOperation {
  tenantId: TenantId, operationId: UUID, credential: CredentialRef, bindingId: Text, reason: RotationReason,
  policyId: UUID, policyVersion: Long, configDigest: Text, evidence: Set<Text>, previous: Long?, next: Long,
  nextRef: SecretRef?, preparedAt: Instant?, promotedAt: Instant?, endsAll: Boolean,
  state: PREPARING | READY | CHANGING | CHECKING | AWAITING_CONSUMERS | INVALIDATING | UNRESOLVED
         | COMPLETED | FAILED | ABANDONED,
  calls: List<RotationAttempt>, lastCheck: CheckResult?, checkStartedAt: Instant?, consumers: List<ConsumerState>,
  startedBy: PrincipalRef, startedAt: Instant, dueBy: Instant, endedAt: Instant?, endCode: ErrorCode?
}
RotationReason = INITIAL | DUE | GRANT_END | TAKEOVER | COMPROMISE | ORDERED
RotationAttempt {
  kind: CHANGE | INVALIDATE, startedAt: Instant, deadline: Instant, orderedBy: PrincipalRef?,
  result: APPLIED | NOT_SENT | REJECTED | UNKNOWN?, lateUntil: Instant?, unbounded: Boolean
}
ConsumerState { consumerId: Text, state: PENDING | CONFIRMED | FAILED | OVERDUE, at: Instant? }
```

- Je Credential ist höchstens ein Vorgang weder `COMPLETED` noch `FAILED` noch `ABANDONED`.
- `previous` ist leer, wenn PAM keine frühere Generation kennt, etwa beim Startpasswort oder nach einer Übernahme.
- `result` ohne Wert heißt, dass keine Antwort festgehalten ist; nach einem Neustart zählt das als `UNKNOWN`.
- Ein Aufruf kann noch wirken bis `lateUntil`, mit `unbounded` bis zu `PROCESS_ENDED`. Das gilt auch nach `APPLIED`,
  nicht für `NOT_SENT` und `REJECTED` und nicht für einen einzelnen `change` oder `invalidate`, dessen Wirkung `check`
  gezeigt hat. Ist `change` wiederholt, gilt es für jeden seiner Aufrufe außer `NOT_SENT` und `REJECTED`.
- `dueBy` verschiebt sich um die Zeit, die der Vorgang an einem planmäßig deaktivierten Konto wartet (LH-FA-07.a).
- `CHECKING` umfasst Schritt 5 und die Prüfung in Schritt 8. `INVALIDATING` dauert an, solange die alte Generation noch
  gilt.
- `evidence` und `configDigest` nennen die Nachweise und die Fassung, unter denen der Vorgang begann (`SPEC-006`).
- `operationId` wird nie wiederverwendet. `PROCESS_ENDED` (`SPEC-039`) nennt sie in `exposures`, nach einem Restore die
  `credentialId`, wenn der Vorgang nicht bekannt ist; ebenso `PROCESS_ABANDONED`.

### SPEC-051 — Verwaltetes Credential

```text
ManagedCredential {
  tenantId: TenantId, credential: CredentialRef, bindingId: Text, resource: ResourceRef, targetIdentity: Text,
  current: Long?, currentSince: Instant?, highest: Long, state: KNOWN | UNKNOWN | RETIRED, stateCode: ErrorCode?,
  openReasons: List<OpenReason>, openOperation: UUID?, pendingDestroy: Set<Long>, foreignSince: Instant?, unknownHolders: Boolean,
  version: Long
}
OpenReason { reason: RotationReason, since: Instant, reportedBy: PrincipalRef?, dueBy: Instant, attempted: Boolean }
```

- Es entsteht mit der Aufnahme des Kontos (LH-FA-07.a) und trägt, was über einen einzelnen Vorgang hinaus gilt.
- `current` ist die Generation, die zuletzt im Ziel als `VALID` beobachtet und im Speicher geltend ist; `currentSince`
  ist der Beginn ihres Alters für `maxAge`. `highest` ist die höchste je vergebene Nummer.
- `UNKNOWN` steht mit `CREDENTIAL_STATE_UNKNOWN`. Es endet mit einem abgeschlossenen Wechsel oder, wenn seither kein
  Vorgang aufgegeben ist, sobald Speicher und `check` wieder denselben Stand zeigen.
- `RETIRED` ist es, wenn das Konto fehlt oder eine andere Kennung trägt, kein Vorgang offen ist und kein Aufruf mehr
  wirken kann oder wenn die Bindung ohne Nachfolge stillgelegt ist. Offene Expositionen bestehen fort.
- `attempted` ist wahr, sobald PAM für diesen Anlass von selbst einen Wechsel begonnen hat. PAM setzt es nur in den
  Fällen zurück, die LH-FA-07.a unter „Planmäßig deaktiviertes Konto“ und „Restore“ nennt.
- `unknownHolders` ist wahr, wenn nach einem Restore nicht belegt ist, wer die geltende Generation kennt (LH-FA-06.a).
  Nur ein abgeschlossener Wechsel, dessen Wert nach dem Restore erzeugt wurde, setzt es zurück.
- `pendingDestroy` nennt Generationen, deren Vernichtung aussteht. PAM wiederholt sie bis zum Erfolg.

### SPEC-053 — Herausgaberegel

```text
ReleasePolicy {
  tenantId: TenantId, policyId: UUID, bindingId: Text, class: Text, version: Long, source: ReleaseSource,
  maxAuthenticationAge: Duration, handoverTime: Duration, state: PROPOSED | ACTIVE | RETIRED,
  proposedBy: ActingPerson, approvedBy: ActingPerson?, approvedAt: Instant?, retiredBy: ActingPerson?,
  confirmedDistinct: List<DistinctAccount>
}
ReleaseSource = MANAGED { resourceKeys: Set<Text>?, sharing: EXCLUSIVE | SHARED, acceptedExposure: Text?, maxCheckAge: Duration }
              | DYNAMIC { roles: Set<Text>, maxLease: Duration, retryInterval: Duration }
```

- `resourceKeys` leer heißt alle verwalteten Credentials der Klasse in dieser Bindung. Ein Konto und eine Rolle erfasst
  höchstens eine geltende Regel.
- `confirmedDistinct` nennt die Zielkonten von Sitzungsregeln mit `exclusivePath`, die keine Ressource von PAM sind und
  von denen `approvedBy` bestätigt hat, dass die Regel sie nicht erfasst (`SPEC-065`, LH-FA-08.a, „Alleiniger Weg“).
- `acceptedExposure` ist die Begründung der gemeinsamen Nutzung. Sie ist bei `SHARED` Pflicht und sonst leer.
- `maxAuthenticationAge` ist das höchste Alter der Anmeldung des Empfängers, bei einem Workload seines Nachweises;
  verlangt der Grant ein kleineres, gilt dieses. `handoverTime` ist die Zeit, in der der Empfangsvertrag bestätigen
  muss.
- `retryInterval` ist höchstens ein Viertel von `maxRevocationTime` (`SPEC-018`). Verkürzt der Betreiber dieses später,
  gilt im Betrieb höchstens ein Viertel des neuen Werts. Jede Dauer ist positiv.
- Eine Änderung ist eine neue `version` und verlangt eine neue Freigabe; bis dahin gilt die bisherige. Das Framework
  setzt keine Vorgabewerte ein.

### SPEC-054 — Übergabe

```text
CredentialHandover {
  tenantId: TenantId, operationId: UUID, requestId: UUID?, grantId: UUID, recipient: Recipient, purpose: Text,
  bindingId: Text, policyId: UUID?, policyVersion: Long?, subject: HandoverSubject,
  state: CHECKING | ISSUING | DELIVERING | DELIVERED | UNCONFIRMED | UNRESOLVED | FAILED,
  requestedAt: Instant, deadline: Instant?, consumedAt: Instant?, endedAt: Instant?, endCode: ErrorCode?,
  replaces: UUID?, replacementApproval: UUID?, reconstructed: Boolean
}
ReplacementApproval {
  tenantId: TenantId, approvalId: UUID, replaces: UUID, grantId: UUID, approvedBy: ActingPerson, approvedAt: Instant,
  noSuspicion: Boolean, state: OPEN | USED | EXPIRED
}
Recipient = PERSON { person: ActingPerson } | WORKLOAD { principal: PrincipalRef, assignedPersons: Set<Text>, proofValidUntil: Instant? }
HandoverSubject = MANAGED { credential: CredentialRef, generation: Long }
                | DYNAMIC { class: Text, role: Text, notAfter: Instant, lease: CredentialLease? }
CredentialLease {
  leaseId: Text, account: Text?, expiresAt: Instant, state: ACTIVE | REVOKING | ENDED | MISSING,
  revokeReason: Text?, lastSeenAt: Instant?, dueBy: Instant?
}
```

- `Recipient` hält fest, wer angefordert hat. Bei `PERSON` ist `representedPersonId` leer. `assignedPersons` nennt die
  dem Workload beim Anfordern zugeordneten Personenkennungen; `proofValidUntil` ist das Ende seines Nachweises. Der
  Nachweis selbst steht nirgends. Ob zwei Empfänger derselbe sind, entscheidet `personId` oder `principal`.
- `operationId` vergibt PAM, `requestId` der Aufrufer. Beide werden je Mandant nie wiederverwendet.
- Je Empfänger und Konto oder Rolle ist höchstens eine Übergabe weder `DELIVERED` noch `UNCONFIRMED` noch `FAILED`; eine
  zweite weist PAM ab.
- `lease` steht auch an einer Übergabe, die `FAILED` ist, wenn eine Lease entstanden ist. Offen ist eine Lease, bis sie
  `ENDED` ist.
- `PROCESS_ENDED` und `EXPOSURE_END` (`SPEC-039`) nennen in `exposures` die `operationId`, nach einem Restore Bindung
  und Klasse, wenn die Übergabe nicht bekannt ist.
- `consumedAt` ist mit `DELIVERING` gesetzt und wird nie zurückgesetzt. Von da an gilt der Wert als dem Empfänger
  bekannt.
- `replaces` nennt die vorige Übergabe derselben Generation. Zu jeder Übergabe gibt es höchstens einen Ersatz, der
  verbraucht oder offen ist.
- `ReplacementApproval` ist mit dem Verbrauchen des Ersatzes `USED`. `noSuspicion` ist die Bestätigung der genehmigenden
  Person und muss wahr sein.
- `reconstructed` ist wahr bei einer nach einem Restore nachgebildeten Übergabe. Nur an ihr dürfen `requestId`,
  `policyId`, `policyVersion` und `proofValidUntil` fehlen und `assignedPersons` leer sein.
- `deadline` ist das Ende des laufenden Schritts und ab `CHECKING` gesetzt. Nach ihr gilt LH-FA-06.a, „Ausfall und
  Neustart“.
- Keines der Felder trägt einen Wert oder eine `SecretRef`. `account` ist der Name des erzeugten Kontos und nicht
  geheim.

### SPEC-055 — Empfangsvertrag

Setzt die einbettende Anwendung um. Er gehört zur Schnittstelle für Anwendungen.

```text
PamCredentialReceiver { accept(handover: HandoverInfo, value: SecretValue): Unit }
HandoverInfo {
  operationId: UUID, requestId: UUID, grantId: UUID, recipient: PrincipalRef, purpose: Text, bindingId: Text,
  account: Text?, validUntil: Instant?, deadline: Instant
}
```

- `SecretValue` ist der Typ der BLF (`open-iam:SPEC-095` f)). Der Vertrag gehört zu genau einer Anforderung: Die
  Anwendung übergibt ihn mit ihr, und PAM ruft ihn höchstens einmal auf.
- `accept` kehrt erst zurück, wenn der Wert dem Empfänger über einen geschützten Transport zugestellt ist. Jede Ausnahme
  und jede Rückkehr nach `deadline` ist `UNCONFIRMED`.
- Die Anwendung behält den Wert nicht, legt ihn in keinen Cache und schreibt ihn in keine Ausgabe, auch nicht im
  Fehlerfall. PAM übernimmt aus einer Ausnahme nur ihren Typ, nie ihren Text.
- `validUntil` ist das Ende der Lease, bei einem verwalteten Credential das Ende des Grants. `account` nennt das Konto,
  bei einem verwalteten Credential immer, bei einem dynamischen, wenn es eines gibt.

### SPEC-056 — Ausgabevertrag

Liefert ein Adapter mit `DYNAMIC_CREDENTIAL`.

```text
PamCredentialIssuer {
  issue(call: IssueCall): IssueResult
  revoke(call: LeaseCall): RevokeResult
  find(instance: InstanceView, secrets: SecretRef, query: LeaseQuery): LeaseList
}
IssueCall {
  operationId: UUID, instance: InstanceView, secrets: SecretRef, class: Text, role: Text, notAfter: Instant, deadline: Instant
}
LeaseCall {
  operationId: UUID, instance: InstanceView, secrets: SecretRef, class: Text, leaseId: Text, account: Text?, deadline: Instant
}
LeaseQuery = BY_OPERATION { operationId: UUID }
           | BY_LEASE { leaseId: Text, operationId: UUID, class: Text, account: Text? } | ALL
IssueResult = ISSUED { leaseId: Text, account: Text?, expiresAt: Instant, value: SecretValue }
            | NOT_SENT { code: ErrorCode } | REJECTED { code: ErrorCode } | UNKNOWN { code: ErrorCode }
RevokeResult = ACCEPTED | NOT_SENT { code: ErrorCode } | REJECTED { code: ErrorCode } | UNKNOWN { code: ErrorCode }
LeaseList { leases: List<LeaseView>, complete: Boolean, code: ErrorCode? }
LeaseView { leaseId: Text, operationId: UUID?, class: Text, account: Text?, state: ACTIVE | ENDED, expiresAt: Instant? }
IssueDecl { class: Text, lateEffectBound: Duration? }
```

- `IssueDecl` steht im Profil (`SPEC-001`), je Klasse genau eine. `lateEffectBound` ist die Zeit, nach der ein
  abgesendetes `issue` nachweislich nicht mehr wirkt; der Nachweis für `ISSUE` belegt sie, sonst gilt sie als nicht
  angegeben.
- Die Operationen heißen `ISSUE` und `FIND` (`DYNAMIC_CREDENTIAL`) und `REVOKE` (`CREDENTIAL_REVOCATION`). Alle drei
  sind nachzuweisen.
- `operationId` ist in jedem Aufruf die der Übergabe (`SPEC-054`).
- `issue` erzeugt höchstens eine Lease und wird im Adapter nicht wiederholt. Der Adapter hinterlegt beim
  Credential-Dienst `operationId` und eine Kennung von Installation und Adapterinstanz so, dass `find` die Lease darüber
  findet. Kann er das nicht, deklariert er `DYNAMIC_CREDENTIAL` nicht.
- `expiresAt` ist das Ende, das der Credential-Dienst durchsetzt. Kennt er nur eine relative Laufzeit, wählt der Adapter
  sie so, dass sie `notAfter` nicht überschreitet.
- `NOT_SENT`, `REJECTED` und `UNKNOWN` bedeuten dasselbe wie in `SPEC-043`; nach `deadline` sendet der Adapter nichts
  mehr.
- `ENDED` verlangt den Beleg, dass das Credential im Ziel nicht mehr gilt. Kennt der Dienst die Lease nicht mehr, prüft
  der Adapter im Ziel, etwa ob das Konto noch besteht. Belegt er dort das Ende, meldet er sie bei `BY_LEASE` als
  `ENDED`; sonst fehlt sie in der Liste. Nur mit `complete = true` sagt das Fehlen, dass der Dienst sie nicht kennt. Der
  Nachweis für `FIND` belegt `ENDED` nach Ablauf und nach Widerruf.
- `ALL` liefert genau die Leases, die diese Adapterinstanz dieser Installation ausgegeben hat, nie fremde.
- Der Nachweis einer neuen Adapterversion für `FIND` und `REVOKE` belegt auch Leases, die die vorige ausgegeben hat.
  Belegt er das nicht, gilt LH-FA-18.b, „Aktualisierung“, Schritt 1.
- `revoke` beendet nur die genannte Lease. Ein zweiter Aufruf bewirkt nichts anderes als der erste.
- Der Wert in `ISSUED` steht nur im Arbeitsspeicher des laufenden Aufrufs. PAM schreibt das Ergebnis nicht als Ganzes
  fest, sondern allein `leaseId`, `account` und `expiresAt`.
- Das Testkit prüft mindestens: Absturz nach dem Absenden und Wiederfinden über `operationId`, kein zweites `issue`, ein
  Ende nicht nach `notAfter`, Ungültigkeit im Ziel bei `ENDED`, wiederholtes `revoke`, fehlende Lease ohne neue Ausgabe
  und ein markiertes Testsecret, das in keiner Ausgabe erscheint.

### SPEC-063 — Zuordnung eines Workloads

Setzt die einbettende Anwendung um. Der Vertrag gehört zur Schnittstelle für Anwendungen und liest allein.

```text
PamWorkloadAssignments { assignedPersons(tenantId: TenantId, workload: PrincipalRef): AssignmentResult }
AssignmentResult = ASSIGNED { personIds: Set<Text> } | NOT_FOUND | UNREADABLE { code: ErrorCode }
```

- `ASSIGNED` nennt jede Person, die den Workload jetzt betreibt oder verändern kann oder an seine Zugangsdaten gelangt.
  `personIds` sind Kennungen derselben Art wie `personId` in `ActingPerson` (`SPEC-034`).
- `NOT_FOUND` heißt, dass die maßgebliche Quelle erreichbar ist und den Workload in diesem Mandanten sicher nicht mehr
  führt. PAM behandelt die jetzige Zuordnung dann als leer; die an Übergaben und Zulassungen festgehaltenen zählen
  weiter.
- Jeder Zweifel ist `UNREADABLE`: eine nicht erreichbare oder unvollständige Quelle, ein Fehler, eine Zeitüberschreitung
  oder eine veraltete Kopie. Dasselbe gilt, wenn der Vertrag eine Ausnahme wirft oder nicht eingebunden ist. Es gilt
  dann „Zuordnung nicht lesbar“ (LH-FA-18.a).
- PAM fragt bei jeder Prüfung neu und verwendet keine frühere Antwort. Ohne eingebundenen Vertrag bleibt die Komposition
  betriebsbereit, gibt aber keinem Workload etwas heraus. Die Zuordnung gilt dann auf Dauer als nicht lesbar: Auch die
  übrigen Handlungen, die PAM dabei ablehnt, sind an Ressourcen mit begünstigten Workloads nicht möglich, ebenso
  Wechselregeln mit Verbrauchern. PAM meldet das bei jedem Start.

**Grenze:** Ob die Anwendung alle Personen nennt, kann PAM nicht prüfen.

### SPEC-065 — Sitzungsregel

```text
SessionPolicy {
  tenantId: TenantId, policyId: UUID, bindingId: Text, class: Text, resourceKeys: Set<Text>?, accounts: List<SessionAccount>,
  operations: Set<Text>, version: Long, maxAuthenticationAge: Duration, admissionTime: Duration, maxSessionTime: Duration, maxParallel: Int,
  observationInterval: Duration, maxObservationGap: Duration, recording: RecordingRule,
  recordingProtection: Text?, exclusivePath: Boolean,
  mediatorConsumerId: Text?, unknownSessions: REPORT | TERMINATE, state: PROPOSED | ACTIVE | RETIRED,
  proposedBy: ActingPerson, approvedBy: ActingPerson?, approvedAt: Instant?, retiredBy: ActingPerson?,
  confirmedDistinct: List<DistinctAccount>
}
SessionAccount { resourceKey: Text, name: Text, account: ResourceRef? }
DistinctAccount { bindingId: Text, resourceKey: Text, name: Text }
RecordingRule = NOT_REQUIRED | REQUIRED { onRecordingLoss: TERMINATE | LIMIT { maxRemaining: Duration, reason: Text } }
```

- `resourceKeys` leer heißt alle Ressourcen der Klasse in dieser Bindung. Eine Ressource erfasst höchstens eine geltende
  Regel.
- `accounts` nennt je Ressource die zulässigen Zielkonten. Eine Ressource ohne Eintrag ist selbst das Zielkonto; bei
  leerem `resourceKeys` ist das für alle verlangt, denn für später angelegte Ressourcen fehlte sonst die Zuordnung. PAM
  weist die Regel sonst ab.
- `account` verweist auf das Konto als Ressource von PAM. Ist es dort keine, bleibt das Feld leer, und wer freigibt,
  bekommt das angezeigt. `exclusivePath` ist dann nur zulässig, wenn der Vermittler das Credential je Sitzung selbst
  erzeugt.
- `confirmedDistinct` nennt die eigenen Zielkonten ohne `account`, von denen `approvedBy` bei `exclusivePath` bestätigt
  hat, dass keine Herausgaberegel sie erfasst. `DistinctAccount` nennt Bindung und Ressource der Sitzungsregel und den
  Namen des Zielkontos.
- `admissionTime` ist die Zeit, in der die Sitzung nach der Zulassung beginnen darf, `maxSessionTime` ihre längste
  Dauer.
- `maxParallel` zählt offene Zulassungen und Sitzungen je Empfänger und Ressource und ist mindestens 1.
- `mediatorConsumerId` nennt den Vermittler unter den Verbrauchern jeder Wechselregel, die ein Zielkonto erfasst
  (`SPEC-044`). Bei `exclusivePath` und verwaltetem Credential ist er Pflicht, und diese Wechselregeln haben keinen
  anderen Verbraucher.
- `observationInterval` ist höchstens ein Viertel von `maxRevocationTime` (`SPEC-018`) und kleiner als
  `maxObservationGap`; dieses ist nicht größer als `retention` der Klasse (`SPEC-068`). Sonst weist PAM die Regel ab.
  Verkürzt der Betreiber `maxRevocationTime` später, gilt im Betrieb höchstens ein Viertel des neuen Werts. Jede Dauer
  ist positiv.
- Eine Änderung ist eine neue `version` und verlangt eine neue Freigabe; bis dahin gilt die bisherige. Das Framework
  setzt keine Vorgabewerte ein.
- `recordingProtection` nennt den Beleg, dass das System der Aufzeichnungen Zugriff, Ausgabe und Löschung getrennt
  autorisiert und auditiert (LH-FA-16.a). Bei `REQUIRED` ist es Pflicht; fehlt es, lässt PAM unter der Regel keine
  Sitzung zu, deren Grant eine Aufzeichnung verlangt.

### SPEC-066 — Sitzungszulassung

```text
SessionAdmission {
  tenantId: TenantId, operationId: UUID, requestId: UUID?, grantId: UUID, recipient: Recipient, purpose: Text,
  bindingId: Text, resource: ResourceRef, accountName: Text?, account: ResourceRef?, operations: Set<Text>,
  policyId: UUID?, policyVersion: Long?, recordingRequired: Boolean,
  state: CHECKING | AUTHORIZING | OPEN | USED | WITHDRAWING | WITHDRAWN | EXPIRED | UNRESOLVED | FAILED,
  admissionId: Text?, requestedAt: Instant, deadline: Instant, openUntil: Instant?, notAfter: Instant?,
  endedAt: Instant?, endCode: ErrorCode?, reconstructed: Boolean,
  connectAt: Text?
}
```

- `Recipient` ist der Typ aus `SPEC-054`; `assignedPersons` nennt darin die Personen, die dem Workload bei der Zulassung
  zugeordnet waren. `operationId` vergibt PAM, `requestId` der Aufrufer; beide werden je Mandant nie wiederverwendet.
- `accountName` und `account` nennen das Zielkonto nach `SPEC-065`; ohne `accountName` ist es die Ressource selbst.
- `reconstructed` ist wahr bei einer nach einem Restore nachgebildeten Zulassung. Nur an ihr dürfen `requestId`,
  `policyId` und `policyVersion` fehlen; dann treten ein Viertel von `maxEnvironmentAge` an die Stelle von
  `observationInterval`, `maxEnvironmentAge` an die von `maxObservationGap` und `TERMINATE` an die von
  `onRecordingLoss`. `recordingRequired` ist wahr, wenn der belegte Grant die Aufzeichnung verlangt oder das nicht
  feststeht; `purpose` kommt aus dem Grant, und `deadline` ist der Zeitpunkt der Nachbildung.
- `PROCESS_ENDED` und `EXPOSURE_END` (`SPEC-039`) nennen in `exposures` die `operationId`, bei einer fremden Sitzung
  deren `sessionId`, nach einem Restore Bindung und Klasse, wenn die Zulassung nicht bekannt ist.

### SPEC-067 — Beobachtete Sitzung

```text
AccessSession {
  tenantId: TenantId, bindingId: Text, sessionId: Text?, operationId: UUID?, resource: ResourceRef?,
  principal: PrincipalRef?, accountName: Text?, foreignInstallation: Boolean, startedAt: Instant?,
  state: ACTIVE | TERMINATING | ENDED | MISSING, recording: NONE | ACTIVE | INTERRUPTED | UNDETERMINED,
  recordingRef: Text?, recordingGaps: List<RecordingGap>, lastSeenAt: Instant, endReason: Text?, endedAt: Instant?,
  dueBy: Instant?
}
RecordingGap { from: Instant, to: Instant? }
RecordingOutage { tenantId: TenantId, bindingId: Text, class: Text, from: Instant, to: Instant? }
```

- Der Eintrag gibt wieder, was PAM beobachtet hat. Er ist kein Sollzustand, und PAM stellt aus ihm nie eine Sitzung her.
- `operationId` nennt die Zulassung; ohne sie ist die Sitzung nicht von PAM zugelassen. `sessionId` fehlt nur bei einer
  Sitzung, die PAM allein aus ihrer Zulassung schließt; sie ist `MISSING` oder nach festgestelltem Ende `ENDED`.
- `principal` ist die Identität, die der Vermittler authentisiert hat, `accountName` das Konto, mit dem er am Ziel
  angemeldet ist.
- `RecordingOutage` hält einen Ausfall der Aufzeichnung fest; ohne `to` ist er offen. `from` ist dort und in
  `RecordingGap` die letzte Beobachtung, die eine laufende Aufzeichnung zeigte, sonst der Beginn der Sitzung oder die
  erste Beobachtung des Ausfalls.
- `recordingRef` ist die Referenz im Aufzeichnungssystem, nie ein Inhalt. Sie steht in keinem gewöhnlichen
  Audit-Ereignis.

### SPEC-068 — Sitzungsverträge

Liefert ein Adapter je nach Fähigkeit: `PamSessionAuthorizer` mit `SESSION_AUTHORIZATION`, `PamSessionObserver` mit
`SESSION_OBSERVATION`, `PamSessionController` mit `SESSION_TERMINATION`. Ein Adapter bietet nur an, was er kann.

```text
PamSessionAuthorizer {
  authorize(call: AdmissionCall): AdmissionResult
  withdraw(call: SessionControlCall): ControlResult
}
PamSessionObserver { observe(instance: InstanceView, secrets: SecretRef, query: SessionQuery): SessionObservation }
PamSessionController { terminate(call: SessionControlCall): ControlResult }
AdmissionCall {
  operationId: UUID, instance: InstanceView, secrets: SecretRef, class: Text, resourceKey: Text, accountName: Text?,
  operations: Set<Text>, recipient: PrincipalRef, recordingRequired: Boolean, openUntil: Instant, notAfter: Instant, deadline: Instant
}
SessionControlCall {
  operationId: UUID?, instance: InstanceView, secrets: SecretRef, class: Text, targetId: Text, deadline: Instant
}
SessionQuery = BY_OPERATION { operationId: UUID } | BY_SESSION { sessionId: Text } | ALL
AdmissionResult = AUTHORIZED { admissionId: Text, connectAt: Text? }
                | NOT_SENT { code: ErrorCode } | REJECTED { code: ErrorCode } | UNKNOWN { code: ErrorCode }
ControlResult = ACCEPTED | NOT_SENT { code: ErrorCode } | REJECTED { code: ErrorCode } | UNKNOWN { code: ErrorCode }
SessionObservation {
  admissions: List<AdmissionView>, sessions: List<SessionView>, recording: List<RecordingHealth>,
  complete: Boolean, code: ErrorCode?
}
RecordingHealth { class: Text, state: WORKING | INTERRUPTED | UNDETERMINED }
AdmissionView {
  admissionId: Text, operationId: UUID?, class: Text, resourceKey: Text?, recipient: PrincipalRef?,
  foreignInstallation: Boolean, state: OPEN | USED | CLOSED, connectAt: Text?
}
SessionView {
  sessionId: Text, operationId: UUID?, class: Text, resourceKey: Text?, accountName: Text?, principal: PrincipalRef?,
  foreignInstallation: Boolean, startedAt: Instant?, state: ACTIVE | ENDED,
  recording: NONE | ACTIVE | INTERRUPTED | UNDETERMINED, recordingRef: Text?, endedAt: Instant?,
  undetermined: Set<PRINCIPAL | RESOURCE | ACCOUNT>
}
SessionDecl { class: Text, lateEffectBound: Duration?, retention: Duration }
```

- `SessionDecl` steht im Profil (`SPEC-001`), je Klasse genau eine. `lateEffectBound` ist die Zeit, nach der ein
  abgesendetes `authorize` nachweislich nicht mehr wirkt; der Nachweis für `AUTHORIZE` belegt sie, sonst gilt sie als
  nicht angegeben. `retention` ist die Zeit, die `observe` eine benutzte Zulassung und eine beendete Sitzung nach deren
  Ende nachweislich noch nennt.
- Die Operationen heißen `AUTHORIZE` und `WITHDRAW` (`SESSION_AUTHORIZATION`), `OBSERVE` (`SESSION_OBSERVATION`) und
  `TERMINATE` (`SESSION_TERMINATION`).
- `authorize` lässt höchstens eine Sitzung zu, nur für `recipient`, diese Ressource, dieses Zielkonto und diese
  Operationen, und wird im Adapter nicht wiederholt. Der Vermittler authentisiert den Empfänger selbst. Lässt sich
  `recipient` dort nicht eindeutig zuordnen, ist das Ergebnis `NOT_SENT`.
- Bei `recordingRequired` lässt der Vermittler die Sitzung nur mit laufender Aufzeichnung beginnen; der Nachweis für
  `SESSION_RECORDING` belegt das.
- `connectAt` nennt den Ort der Anmeldung und enthält kein Geheimnis und kein Ticket.
- Der Vermittler beendet die Sitzung spätestens an `notAfter`. Kennt er nur eine relative Laufzeit, wählt der Adapter
  sie so, dass sie bei einem Beginn bis `openUntil` `notAfter` nicht überschreitet. Dass das auch ohne PAM gilt, belegt
  der Nachweis für `ABSOLUTE_EXPIRY`.
- Der Adapter hinterlegt beim Vermittler `operationId` und eine Kennung von Installation und Adapterinstanz so, dass
  `observe` Zulassung und Sitzung darüber findet. Kann er das nicht, deklariert er `SESSION_AUTHORIZATION` nicht.
- `ALL` liefert jede Zulassung und Sitzung im Bereich der Adapterinstanz, auch fremde; diese tragen keine `operationId`.
  Was der Adapter an der hinterlegten Kennung einer anderen Installation zuordnet, kennzeichnet er mit
  `foreignInstallation`.
- `complete` ist wahr, wenn die Antwort alles nennt, was `query` verlangt. Als vollständiges `observe` der
  Adapterinstanz zählt nur `ALL` mit `complete = true`.
- `OPEN` heißt, dass mit der Zulassung noch eine Sitzung beginnen kann; bei `USED` und `CLOSED` ist das ausgeschlossen.
  Zu einer `USED` Zulassung nennt dieselbe Antwort ihre Sitzung, auch eine beendete, solange `retention` läuft.
- `accountName` fehlt in `SessionView`, wenn der Vermittler sich mit der Ressource selbst anmeldet. Kann der Adapter bei
  einer eigenen Zulassung Identität, Ressource oder Zielkonto nicht feststellen, lässt er das Feld leer und nennt es in
  `undetermined` dieser Sitzung. Das ist keine Abweichung; PAM meldet es.
- `recording` nennt den Stand des Aufzeichnungsdienstes je Klasse mit `SESSION_RECORDING`, unabhängig von laufenden
  Sitzungen.
- `ENDED` verlangt den Beleg, dass die Verbindung zum Ziel nicht mehr besteht. Kennt der Vermittler die Sitzung nicht
  mehr, prüft der Adapter im Ziel oder in dessen Verlauf; ohne Beleg fehlt sie in der Antwort.
- `withdraw` und `terminate` wirken nur auf `targetId`, die `admissionId` oder `sessionId`. Ein zweiter Aufruf bewirkt
  nichts anderes als der erste. `NOT_SENT`, `REJECTED` und `UNKNOWN` bedeuten dasselbe wie in `SPEC-043`.
- Der Nachweis einer neuen Adapterversion für `OBSERVE`, `WITHDRAW` und `TERMINATE` belegt auch Sitzungen, die die
  vorige zugelassen hat. Belegt er das nicht, gilt LH-FA-18.b, „Aktualisierung“, Schritt 1.
- Das Testkit prüft mindestens: Absturz nach dem Absenden und Wiederfinden über `operationId`, kein zweites `authorize`,
  eine zweite Sitzung mit derselben Zulassung, eine Anmeldung mit fremder Identität, Beginn nach `openUntil`, Ende an
  `notAfter` bei ausgefallenem PAM, Ausfall der Aufzeichnung vor und während einer Sitzung und ohne laufende Sitzung,
  eine Sitzung, die zwischen zwei Abfragen beginnt und endet, `withdraw` während des Beginns, wiederholtes `withdraw`
  und `terminate` und eine fehlende Sitzung ohne neue Zulassung.

### SPEC-077 — Notfallregel

```text
EmergencyPolicy {
  tenantId: TenantId, policyId: UUID, version: Long, bindingId: Text, class: Text, access: EmergencyAccess,
  operations: Set<Text>, triggerPersons: Set<Text>, authentication: List<AuthenticationRequirement>,
  conditions: Set<GrantCondition>, maxDuration: Duration, notify: List<NotifyRecipient>, reviewWithin: Duration,
  testInterval: Duration, evidenceStoreId: Text, dependencies: List<EmergencyDependency>, externalPath: ExternalPath?,
  survivors: Survivors?, conveys: Set<ConveyedRight>, prerequisites: List<PrerequisiteDecl>, provisionWithin: Duration?,
  state: PROPOSED | ACTIVE | RETIRED, proposedBy: ActingPerson, proposedAt: Instant, approvedBy: ActingPerson?,
  approvedAt: Instant?, retiredBy: ActingPerson?
}
EmergencyAccess = RELEASE { resourceKey: Text } | RELEASE_DYNAMIC { role: Text }
                | SESSION { resourceKey: Text, accountName: Text?, rotateAfterSession: Boolean }
                | PROVISIONED { resourceKey: Text, mappingId: UUID, mappingVersion: Long }
AuthenticationRequirement { method: Text, maxAge: Duration }
NotifyRecipient { principal: PrincipalRef, personId: Text? }
EmergencyDependency { system: Text, onFailure: Text }
ExternalPath { location: Text, account: ResourceRef?, noneEvidence: Text? }
```

- `prerequisites` nennt Voraussetzungen außerhalb von PAM (`SPEC-130`). Bei `PROVISIONED` nennt es jede der Abbildung,
  mit eigenem `required` und `onLost`.
- `provisionWithin` ist die Frist, nach der ein nicht bereiter Notfall eskaliert (LH-FA-19.a, „Unvollständig“). Sie ist
  Pflicht, außer bei `PROVISIONED`; dort gilt die der Abbildung.
- `triggerPersons` nennt einzelne Personen, keine Gruppen und keine Workloads, und ist nicht leer.
- `authentication` nennt die zulässigen Verfahren; eines davon genügt. Die Liste ist nicht leer. `conditions` nennt die
  Bedingungen des Grants (`SPEC-087`).
- `mappingId` und `mappingVersion` nennen die freigegebene Abbildung, nach der das Recht entsteht (LH-FA-18.a, Schritt
  7). Sie enthält nur Teile `PROVISIONED`. Wer freigibt, sieht das Recht. Ändert sich die Abbildung, verlangt das eine
  neue Fassung.
- `survivors` (`SPEC-088`) ist Pflicht, außer bei `PROVISIONED`; dort gilt die Abbildung. `conveys` nennt, was der
  Zugang im Ziel erlaubt; wer freigibt, sieht es. Bei `PROVISIONED` ist es leer.
- `rotateAfterSession` ist nur zulässig, wenn für das Zielkonto eine Wechselregel gilt; sonst weist PAM die Regel ab.
- `notify` enthält mindestens einen Empfänger mit `personId`, der nicht in `triggerPersons` steht. Ohne `personId` ist
  er keine Person, etwa eine Leitstelle.
- `location` beschreibt, wo der Weg außerhalb von PAM beschrieben ist, und enthält kein Geheimnis. Fehlt `account`,
  bekommt das angezeigt, wer freigibt. `noneEvidence` nennt den Nachweis, dass bei diesem Weg nichts den Wechsel des
  Kontos überlebt; es setzt `account` voraus und zählt nur, wenn das gemeldete Konto dieses ist. Fehlt es, sieht das,
  wer freigibt.
- Mehrere Regeln für dasselbe Notfallziel sind zulässig; Stand und Sperren gelten für alle (`SPEC-086`). Wer freigibt,
  sieht die anderen. Jede Dauer ist positiv.
- Eine Änderung ist eine neue `version` und verlangt eine neue Freigabe; bis dahin gilt die bisherige. Das Framework
  setzt keine Vorgabewerte ein.

### SPEC-078 — Notfallauslösung

```text
EmergencyUse {
  tenantId: TenantId, useId: UUID, requestId: UUID?, policyId: UUID, policyVersion: Long, grantId: UUID?,
  target: EmergencyTarget?, person: ActingPerson?, reason: Text?, drill: Boolean, external: Boolean, startedAt: Instant, notAfter: Instant?,
  state: ACTIVE | ENDING | CLEARED | FAILED, endedAt: Instant?, clearedAt: Instant?, notifications: List<NotificationState>,
  evidence: AUDIT | SUBSTITUTE | TRANSFERRED | INCOMPLETE,
  reportedBy: ActingPerson?, review: PENDING | JUSTIFIED | NOT_JUSTIFIED | NOT_REQUIRED, reviewedBy: ActingPerson?, reviewedAt: Instant?, reviewReason: Text?,
  lastSequence: Long?, reconstructed: Boolean
}
NotificationState { recipient: PrincipalRef, state: PENDING | DELIVERED | FAILED, at: Instant? }
```

- Sie ist offen, bis sie `CLEARED` oder `FAILED` ist. `FAILED` heißt, dass nur ein Ersatznachweis, aber kein Grant
  entstand; eine nachträgliche Prüfung entfällt, und nur dann ist `review` `NOT_REQUIRED`. `CLEARED` heißt, dass jeder
  Zugang aus ihr nachweislich beendet und jedes geforderte Credential gewechselt ist, bei externer Nutzung ohne
  möglichen Wechsel oder ohne `noneEvidence` (`SPEC-077`) außerdem, dass zwei Personen das Ende festgestellt haben. Es
  gilt die Fassung der Regel, unter der die Nutzung gemeldet wurde.
- `external` ist wahr, wenn eine Person die Nutzung eines Wegs außerhalb von PAM gemeldet hat; sie ist dann sofort
  `ENDING`, und `reportedBy` nennt diese Person. Nur bei `external`, `reconstructed` oder `FAILED` dürfen `requestId`,
  `grantId`, `person`, `reason` und `notAfter` fehlen.
- `target` nennt das Notfallziel (`SPEC-086`), bei externer Nutzung das genannte Konto. Es ändert sich nur durch eine
  Nachfolge (LH-FA-18.b) und fehlt nur, wenn bei `external` oder `reconstructed` kein Konto bekannt ist.
- Bei externer Nutzung ist `person` die nutzende Person, soweit sie bekannt ist.
- `INCOMPLETE` heißt, dass Nachweise fehlen. Die nachträgliche Prüfung ist dann möglich, zeigt die Lücke aber an.

### SPEC-079 — Ersatznachweis

```text
PamEmergencyEvidence {
  append(storeId: Text, entry: EvidenceEntry): STORED | NOT_STORED
  read(storeId: Text, tenantId: TenantId, useId: UUID?, since: Instant?): EvidenceResult
}
EvidenceEntry {
  tenantId: TenantId, entryId: UUID, kind: USE | REFUSAL | TEST, useId: UUID?, sequence: Long?, at: Instant,
  event: Text, previousDigest: Text?
}
EvidenceResult { entries: List<EvidenceEntry>, complete: Boolean }
```

- Den Vertrag setzt die Anwendung um. Ohne ihn bleibt die Komposition betriebsbereit, PAM gibt aber keine Notfallregel
  frei.
- `STORED` heißt dauerhaft gespeichert. Jede Ausnahme und jede Zeitüberschreitung zählt als `NOT_STORED`. Ein zweites
  `append` mit gleicher `entryId` ändert nichts. `useId` und `sequence` sind bei `USE` Pflicht und fehlen sonst;
  `sequence` zählt je Auslösung lückenlos ab 1. PAM hält jeden weiteren Eintrag samt `entryId` mit `lastSequence` fest,
  bevor es ihn sendet, und wiederholt nach einem Absturz denselben. So vergeben zwei Prozesse nie dieselbe Nummer.
- Die Ablage hängt nicht vom Audit ab, wird nicht zusammen mit der Datenhaltung zurückgesetzt und schützt Einträge gegen
  unbemerkte Änderung und Löschung. Das sichert der Betreiber zu; PAM erkennt an `sequence` und `previousDigest` nur
  Lücken und Änderungen.
- `event` enthält dieselben Angaben wie das Audit-Ereignis, nie ein Credential und keine `SecretRef`.

### SPEC-085 — Benachrichtigung im Notfall

```text
PamEmergencyNotifier { notify(message: EmergencyMessage): DELIVERED | FAILED }
EmergencyMessage {
  tenantId: TenantId, messageId: UUID, kind: STARTED | ENDED | POLICY_RETIRED | EXTERNAL_USE | TEST,
  recipient: PrincipalRef, policyId: UUID, useId: UUID?, person: PrincipalRef?, reason: Text?, notAfter: Instant?
}
```

- Den Vertrag setzt die Anwendung um. Ohne ihn bleibt die Komposition betriebsbereit, PAM gibt aber keine Notfallregel
  frei.
- `DELIVERED` heißt, dass der Kanal die Nachricht für diesen Empfänger angenommen hat, nicht dass er sie gelesen hat.
  Jede Ausnahme und jede Zeitüberschreitung zählt als `FAILED`.
- Eine Wiederholung trägt dieselbe `messageId`; mehrfache Zustellung ist zulässig. Die Nachricht enthält kein Geheimnis
  und keine `SecretRef`.

### SPEC-086 — Notfallziel

```text
EmergencyTargetState {
  tenantId: TenantId, target: EmergencyTarget, state: FREE | IN_USE | RESTORING, freeSince: Instant?,
  openUses: Set<UUID>,
  tests: List<PathTest>, suspensions: List<Suspension>
}
EmergencyTarget = RESOURCE { resource: ResourceRef } | ROLE { bindingId: Text, class: Text, role: Text }
                | UNMANAGED_ACCOUNT { resource: ResourceRef, accountName: Text }
PathTest { policyId: UUID, policyVersion: Long, at: Instant, passed: Boolean, code: ErrorCode? }
Suspension { personId: Text, useId: UUID, since: Instant }
```

- Ist das Zielkonto einer Sitzung eine Ressource von PAM, auch an einer anderen Bindung, ist es das Ziel (`SPEC-065`).
  `UNMANAGED_ACCOUNT` gilt nur für andere.
- `openUses` nennt jede offene Auslösung, die auf das Ziel wirkt (`SPEC-078`); mehr als eine entsteht nur durch
  gemeldete externe Nutzungen, einen Restore oder eine Nachfolge (LH-FA-18.b). `FREE` verlangt, dass die Liste leer ist.
  `freeSince` ist der Zeitpunkt, zu dem das Ziel zuletzt `FREE` wurde, beim ersten Anlegen der des Datensatzes. `at` in
  `PathTest` ist der Beginn der Prüfung.
- `suspensions` setzt allein PAM nach `NOT_JUSTIFIED`, mit dem Zeitpunkt der Entscheidung als `since`; eine Nachfolge
  kann ihn auf den Übergang setzen (LH-FA-18.b). Eine Sperre schließt die Person bei jeder Regel aus, deren `proposedAt`
  nicht nach `since` liegt. Einträge werden nie entfernt.
- Der Datensatz bleibt bestehen, auch wenn keine Regel mehr für das Ziel gilt.

### SPEC-087 — Zugriffsvorgabe

```text
AccessPolicy {
  tenantId: TenantId, policyId: UUID, version: Long, recipients: Set<SubjectSelector>, resources: Set<ResourceSelector>,
  operations: Set<Text>, access: Set<RELEASE | SESSION | PROVISIONED>, conditions: Set<GrantCondition>,
  purposes: Set<Text>, authentication: List<AuthenticationRequirement>, maxDuration: Duration,
  maxTotalDuration: Duration, cooldown: Duration,
  approval: ApprovalRule, state: PROPOSED | ACTIVE | RETIRED, proposedBy: ActingPerson, proposedAt: Instant,
  approvedBy: ActingPerson?, approvedAt: Instant?, retireRequestedBy: ActingPerson?, retiredBy: ActingPerson?,
  retiredAt: Instant?
}
SubjectSelector = PERSON { personId: Text } | WORKLOAD { principal: PrincipalRef } | GROUP { groupId: Text }
ResourceSelector = RESOURCE { resource: ResourceRef } | CLASS { bindingId: Text, class: Text }
GrantCondition = MFA | SESSION_RECORDING | EXCLUSIVE_SESSION_PATH | NO_CREDENTIAL_DISCLOSURE | ABSOLUTE_EXPIRY
               | RIGHTS_BOUNDED
ApprovalRule {
  required: Int, approvers: Set<SubjectSelector>, authentication: List<AuthenticationRequirement>,
  decideWithin: Duration, delegationAllowed: Boolean, excludeHolders: Boolean, noApprovalReason: Text?
}
```

- `purposes` nennt die zulässigen Zwecke und ist nicht leer.
- `authentication` gilt beim Antrag für die beantragende Person und bei Herausgabe und Sitzung für den Empfänger; bei
  einem Workload tritt sein Nachweis an ihre Stelle: `method` ist dann das Nachweisprofil aus `proof` (`SPEC-135`), und
  das Alter zählt ab dessen Prüfzeitpunkt. `AuthenticationRequirement` ist der Typ aus `SPEC-077`; eines der genannten
  Verfahren genügt, die Liste ist nicht leer.
- Jede `GrantCondition` entspricht der gleichnamigen Fähigkeit, `MFA` der Fähigkeit `MFA_ENFORCEMENT` und
  `RIGHTS_BOUNDED` der Fähigkeit `RIGHTS_OBSERVATION` an jeder Bindung des Grants (LH-FA-05.a). `MFA` meint die
  Durchsetzung am Ziel, nicht die Anmeldung bei der Anwendung.
- `GROUP` umfasst nur Personen (`SPEC-091`).
- `approvers` nennt Personen und Gruppen, keine Workloads. Bei `required = 0` ist die Menge leer und `noApprovalReason`
  Pflicht; sonst fehlt die Begründung.
- `CLASS` erfasst auch später angelegte Ressourcen der Klasse. Wer freigibt, bekommt das angezeigt.
- `maxTotalDuration` ist nicht kleiner als `maxDuration`. `cooldown` ist die Pause, nach der eine neue Kette beginnen
  darf (LH-FA-03.a, „Gemeinsame Höchstdauer“). Jede Dauer ist positiv.
- `retireRequestedBy` nennt die vorlegende Person, wenn das Zurückziehen zwei verlangt; sonst fehlt es.
- Eine Änderung ist eine neue `version` und verlangt eine neue Freigabe; bis dahin gilt die bisherige. Das Framework
  setzt keine Vorgabewerte ein.

### SPEC-088 — Abbildung eines Grants

```text
GrantMapping {
  tenantId: TenantId, mappingId: UUID, version: Long, resource: ResourceSelector, operations: Set<Text>,
  access: Set<RELEASE | SESSION | PROVISIONED>,
  parts: List<MappingPart>, enforcement: List<ConditionEnforcement>, combined: List<CombinedRight>,
  prerequisites: List<PrerequisiteDecl>, provisionWithin: Duration, revocation: RevocationRule, state: PROPOSED | ACTIVE | SUPERSEDED | RETIRED,
  proposedBy: ActingPerson, approvedBy: ActingPerson?, approvedAt: Instant?, retiredBy: ActingPerson?
}
MappingPart = PROVISIONED { bindingId: Text, class: Text, target: Text, conveys: Set<ConveyedRight>, survivors: Survivors }
            | RELEASE { bindingId: Text, class: Text, account: Text?, role: Text?, conveys: Set<ConveyedRight>, survivors: Survivors }
            | SESSION { bindingId: Text, class: Text, accountName: Text?, conveys: Set<ConveyedRight>, survivors: Survivors }
ConveyedRight { right: Text, at: GRANT_RESOURCE | SCOPE | RESOURCE { resource: ResourceRef } }
CombinedRight { withMapping: UUID, conveys: Set<ConveyedRight> }
ConditionEnforcement { condition: GrantCondition, bindingId: Text, class: Text }
RevocationRule { onConditionLost: END | KEEP_ESCALATED, onHold: KEEP | END, holdTolerance: Duration? }
Survivors { items: List<Survivor>, noneEvidence: Text? }
Survivor { kind: SESSION | TOKEN | DELEGATION | STARTED | UNKNOWN, ending: SurvivorEnding }
SurvivorEnding = TERMINATED_BY { bindingId: Text, class: Text } | EXPIRES { maxLifetime: Duration, evidence: Text }
               | NOT_ENDABLE
```

- Je Ressource, Operation und Menge `access` gilt höchstens eine Abbildung; eine zweite weist PAM bei der Freigabe ab.
  Sie gilt nur für Anträge mit genau dieser Menge `access`.
- `prerequisites` nennt, was der Grant außerhalb von PAM braucht (`SPEC-130`); `name` ist je Abbildung eindeutig.
- `revocation` und `survivors` sind die Entzugsvorgabe (LH-FA-10.a). `holdTolerance` ist nur bei `onHold = END` gesetzt
  und dann Pflicht. Bei `UNKNOWN` ist `ending` immer `NOT_ENDABLE`. `items` ist nur leer, wenn `noneEvidence` den
  Nachweis nennt, dass nichts überlebt. `STARTED` ist, was in einer Sitzung gestartet oder angelegt wurde. `combined`
  nennt Rechte, die erst zusammen mit einer anderen Abbildung entstehen. Das Framework setzt keine Vorgabewerte ein.
- `target` ist die technische Rolle oder Mitgliedschaft, `conveys` nennt alles, was sie im Ziel verschafft, je Recht mit
  der Stelle: an der Ressource des Grants, an einer genannten anderen oder im ganzen Bereich der Bindung.
  `GRANT_RESOURCE` ist die Ressource, für die diese Abbildung gilt, auch in `combined`; beim Entstehen eines Grants
  ersetzt PAM es in `parts` durch diese Ressource. Bei `RELEASE` und `SESSION` nennt `conveys`, was das Konto, die Rolle
  oder die vermittelte Sitzung erlaubt. Weicht das Gelesene davon ab, gelten LH-FA-05.a, auch „Erweiterte Rolle“, und
  LH-FA-14.a, an einer verwalteten Ressource „Abweichungen“ (LH-FA-18.a).
- Führt PAM die Rolle, die Mitgliedschaft oder das Konto selbst als Ressource, ist `target` oder `account` deren
  `resourceKey` in `bindingId` und `class`. Für `accountName` gilt `SPEC-065`. So erkennt PAM, wer dort begünstigt ist.
- `RELEASE` nennt höchstens eines von `account` und `role`; ohne beides ist die Ressource selbst das Konto, bei
  `SESSION` ebenso ohne `accountName`. Bei `CLASS` sind `account` und `accountName` nicht zulässig.
- `SUPERSEDED` ist eine Fassung, die für bestehende Grants weiter gilt; bei `RETIRED` enden sie.

### SPEC-089 — Zugriffsantrag

```text
AccessRequest {
  tenantId: TenantId, requestId: UUID, recipient: SubjectRef, requestedBy: ActingPerson, requestedAt: Instant,
  resources: Set<ResourceRef>, operations: Set<Text>, access: Set<RELEASE | SESSION | PROVISIONED>,
  conditions: Set<GrantCondition>, purpose: Text, justification: Text, notBefore: Instant, notAfter: Instant,
  extends: UUID?,
  policies: List<PolicyVersionRef>, mappings: List<MappingVersionRef>, digest: Text, decisions: List<RequestDecision>,
  state: OPEN | APPROVED | REJECTED | WITHDRAWN | EXPIRED | STALE, withdrawnBy: ActingPerson?,
  consentId: UUID?, grantId: UUID?
}
RequestConsent {
  tenantId: TenantId, consentId: UUID, requesterPersonId: Text, resource: ResourceRef, consentedBy: ActingPerson,
  consentedAt: Instant, usedBy: UUID?
}
SubjectRef = PERSON { personId: Text, principal: PrincipalRef } | WORKLOAD { principal: PrincipalRef }
PolicyVersionRef { policyId: UUID, version: Long }
MappingVersionRef { mappingId: UUID, version: Long }
RequestDecision {
  kind: APPROVE | REJECT, decidedBy: ActingPerson, decidedAt: Instant, digest: Text, reason: Text?,
  assignedPersons: Set<Text>, countsFor: List<ApprovalBasis>
}
ApprovalBasis { policyId: UUID, version: Long, groupId: Text? }
```

- `countsFor` nennt je Vorgabe, für die die Genehmigung zählt, wodurch die Person berechtigt war; ohne `groupId` war sie
  selbst genannt.
- `digest` erfasst alle Felder von `recipient` bis `mappings`. Eine Entscheidung mit anderem `digest` zählt nicht.
- `RequestConsent` ist die Zustimmung des Empfängers nach einem zurückgezogenen Antrag (LH-FA-03.a, Schritt 1).
  `consentedBy` ist der Empfänger selbst. `usedBy` nennt den einen Antrag, der sie verbraucht; dieser verweist mit
  `consentId` darauf. Nennt ein Antrag mehrere solche Ressourcen, weist PAM ihn ab; je Ressource ist ein eigener nötig.
- `access` ist nicht leer. `purpose` ist einer der `purposes` jeder zutreffenden Vorgabe, `justification` die freie
  Begründung.
- `conditions` enthält jede Bedingung aller zutreffenden Vorgaben; weitere darf der Antrag hinzufügen.
- `reason` ist bei `REJECT` Pflicht. `assignedPersons` nennt bei einem Workload die Personen, die ihm bei der
  Entscheidung zugeordnet waren.

### SPEC-090 — Grant

```text
AccessGrant {
  tenantId: TenantId, grantId: UUID, basis: GrantBasis, recipient: SubjectRef, resources: Set<ResourceRef>,
  operations: Set<Text>, access: Set<RELEASE | SESSION | PROVISIONED>, conditions: Set<GrantCondition>, purpose: Text,
  authentication: List<List<AuthenticationRequirement>>, parts: List<MappingPart>, accounts: List<GrantAccount>,
  notBefore: Instant, notAfter: Instant, mappings: List<MappingVersionRef>, replaces: UUID?,
  state: SCHEDULED | ACTIVE | ENDED, endedAt: Instant?, endReason: GrantEndReason?, endedBy: ActingPerson?
}
GrantAccount { part: Int, accountKey: Text, member: Text? }
GrantBasis = REQUEST { requestId: UUID, policies: List<PolicyVersionRef> }
           | EMERGENCY { useId: UUID, policyId: UUID, policyVersion: Long }
GrantEndReason = EXPIRED | REVOKED | REASSESSED | EMERGENCY_ENDED | SUPERSEDED | BINDING_RETIRED
               | RESTORE | RETURNED | ACCESS_MISSING | REVIEW_LAPSED
               | BLOCKED | CONDITION_LOST | BINDING_HELD | PREREQUISITE_LOST
```

- Er enthält kein Geheimnis und keine `SecretRef` und nennt kein Zielprodukt. Nach dem Entstehen ändern sich nur `state`
  und die Angaben zum Ende, bei einer Nachfolge außerdem die Verweise auf die Bindung und auf die übersetzten Fassungen
  von Vorgaben und Abbildungen (LH-FA-02.a) sowie die Namen und Kennungen in `parts` und `accounts` (LH-FA-05.a).
- `accounts` nennt zu jeder Stelle in `parts`, die einem Konto des Empfängers ein Recht gibt, dessen Kennung
  (LH-FA-05.a). `member` ist der Name, unter dem ein Bedarf der BLF dieses Konto als Mitglied nennt; ohne einen solchen
  fehlt er.
- `parts` nennt die Teile mit den festgestellten Konten und Rollen; mehr gibt der Grant nicht frei. Bei einem Notfall
  kommen sie aus `EmergencyAccess` (`SPEC-077`), und `mappings` ist nur bei `PROVISIONED` gesetzt.
- `authentication` enthält je zutreffender Vorgabe deren Liste, bei einem Notfall die der Notfallregel. Jede muss
  erfüllt sein.
- `state` ist der fachliche Zustand. Bereitstellung und Entzug führt PAM getrennt davon; `ENDED` belegt nicht, dass der
  Zugang entzogen ist.
- Welche Grants eine Kette bilden, bestimmt PAM aus den festgehaltenen Grants (LH-FA-03.a, „Gemeinsame Höchstdauer“).
  Beendete hält es dafür mindestens so lange fest, wie sie zu einer Kette zählen können. Ein Notfall-Grant zählt in
  keiner.
- `SUPERSEDED` nennt einen Grant, den seine Verlängerung ersetzt hat, `RETURNED` die Rückgabe durch den Empfänger,
  `ACCESS_MISSING` das Ende nach `END_MISSING` (LH-FA-18.a), `REVIEW_LAPSED` das Ende, weil eine Überprüfung ohne
  Entscheidung ablief (LH-FA-15.a). Nach `END` ist es `REVOKED`. `BLOCKED` nennt eine Zugangssperre, `CONDITION_LOST`
  und `BINDING_HELD` nennen Gründe aus der Entzugsvorgabe (LH-FA-10.a), `PREREQUISITE_LOST` den Wegfall einer
  Voraussetzung (LH-FA-19.a).

### SPEC-091 — Gruppenmitgliedschaft

```text
PamGroupMembership { membership(tenantId: TenantId, groupId: Text, personId: Text): MembershipResult }
MembershipResult = MEMBER | NOT_MEMBER | GROUP_UNKNOWN | UNREADABLE { code: ErrorCode }
```

- Den Vertrag setzt die Anwendung um und berücksichtigt auch mittelbare Mitgliedschaften. Ohne ihn bleibt die
  Komposition betriebsbereit, PAM gibt aber keine Vorgabe frei, die eine Gruppe nennt.
- `GROUP_UNKNOWN` zählt als `NOT_MEMBER`, und PAM meldet es. Jeder Zweifel, jede Ausnahme und jede Zeitüberschreitung
  ist `UNREADABLE`.

### SPEC-097 — Überprüfungsplan

```text
ReviewPlan {
  tenantId: TenantId, planId: UUID, version: Long, scope: Set<ReviewScope>, interval: Duration, decideWithin: Duration,
  remindBefore: Duration, graceAfterOutage: Duration, reviewers: Set<SubjectSelector>, authentication: List<AuthenticationRequirement>,
  excludeApprovers: Boolean, delegationAllowed: Boolean, onLapse: LapseAction, state: PROPOSED | ACTIVE | RETIRED,
  proposedBy: ActingPerson, proposedAt: Instant, approvedBy: ActingPerson?, approvedAt: Instant?,
  retireRequestedBy: ActingPerson?, retiredBy: ActingPerson?, retiredAt: Instant?
}
ReviewScope { kind: ReviewObjectKind, bindingId: Text?, class: Text?, objectId: Text? }
ReviewObjectKind = GRANT | ACCESS_POLICY | GRANT_MAPPING | RELEASE_POLICY | SESSION_POLICY | ROTATION_POLICY
                 | EMERGENCY_POLICY | BINDING
LapseAction { endGrants: Boolean, suspendEmergency: Boolean }
```

- `scope` ist nicht leer. Ohne `bindingId`, `class` und `objectId` erfasst ein Eintrag alle Objekte der Art im
  Mandanten, auch später entstehende.
- `reviewers` nennt Personen und Gruppen, keine Workloads, und ist nicht leer. `authentication` ist nicht leer und gilt
  wie in `SPEC-087`. Ohne `delegationAllowed` zählt keine Entscheidung in Vertretung.
- `endGrants` gilt für ruhende Vorgaben und Abbildungen, `suspendEmergency` für Notfallregeln. Alle übrigen Folgen
  stehen fest (LH-FA-15.a).
- Jede Dauer ist positiv, `remindBefore` ist kleiner als `decideWithin`, und `graceAfterOutage` ist nicht größer.
  Erfassen mehrere Pläne ein Objekt, gilt davon die kürzeste. Das Framework setzt keine Vorgabewerte ein.

### SPEC-098 — Überprüfung

```text
Review {
  tenantId: TenantId, reviewId: UUID, plans: List<ReviewPlanRef>, object: ReviewObjectRef, openedAt: Instant,
  dueAt: Instant, extendedUntil: Instant?, outage: Text?, state: OPEN | CONFIRMED | ENDED | LAPSED | CLOSED, decidedBy: ActingPerson?, decidedAt: Instant?,
  digest: Text?, reason: Text?
}
ReviewPlanRef { planId: UUID, version: Long }
ReviewObjectRef { kind: ReviewObjectKind, objectId: Text, version: Long? }
ReviewStatus {
  tenantId: TenantId, object: ReviewObjectRef, lastConfirmedAt: Instant, suspendedSince: Instant?,
  suspendedBy: UUID?, overdue: Boolean, contested: Boolean
}
```

- Je Objekt ist höchstens eine Überprüfung `OPEN`. `CLOSED` heißt, dass das Objekt vorher endete oder eine neue Fassung
  bekam oder dass kein Plan es mehr erfasst.
- `ReviewStatus` besteht je Objekt. `suspendedSince` ist gesetzt, solange es ruht; `suspendedBy` nennt die Überprüfung,
  die das ausgelöst hat; `LAPSED` wird dort `ENDED`, wenn jemand `END` nachholt, mit Person, Zeitpunkt und Begründung.
  `overdue` und `contested` gelten nur für Objekte, die weiter gelten: nach Ablauf und, bei Wechselregel und Bindung,
  nach `END`.
- `extendedUntil` und `outage` nennen neue Frist und Hindernis nach einer Störung (LH-FA-15.a).
- Bei `BINDING` ist `objectId` die `bindingId`, sonst die UUID des Objekts als Text. `digest` erfasst dort den geltenden
  Stand der Bindung (`SPEC-006`) samt den Ausnahmen aus dem letzten freigegebenen Antrag, der `blfVersion` nennt
  (`SPEC-034`).
- `version` fehlt nur bei Grant und Bindung. `digest` und `reason` sind bei jeder Entscheidung Pflicht.

### SPEC-101 — Bereitstellung

```text
Provisioning {
  tenantId: TenantId, grantId: UUID, state: WAITING | IN_PROGRESS | READY | WITHDRAWING | WITHDRAWN,
  startedAt: Instant?, readyAt: Instant?, dueBy: Instant?, hardExpiry: Boolean, parts: List<PartState>,
  prerequisites: List<PrerequisiteState>, withdrawal: List<RevocationMeasure>
}
PartState {
  index: Int, state: PENDING | REQUESTED | CONFIRMED | FAILED | UNRESOLVED | WITHDRAWN, confirmedAt: Instant?,
  code: ErrorCode?
}
```

- `index` ist die Stelle in `parts` des Grants. `READY` verlangt `CONFIRMED` für jeden Teil und eine geltende
  Bestätigung für jede Voraussetzung mit `required`.
- `PrerequisiteState { decl: PrerequisiteDecl, needId: UUID, requiredAt: Instant?, releasedAt: Instant?, last:
  PrerequisiteStatus? }` hält je Voraussetzung den angemeldeten Bedarf und den zuletzt gelesenen Stand (`SPEC-130`). Ein
  neuer Versuch nach einer Abmeldung bekommt eine neue `needId`; abgemeldete bleiben bis zum Beleg ihres Endes stehen.
- `startedAt` ist der Beginn des laufenden Versuchs, `dueBy` dieser zuzüglich `provisionWithin`, bei einer Rücknahme
  deren Beginn zuzüglich `maxRevocationTime`. `hardExpiry` ist wahr, wenn der Grant `ABSOLUTE_EXPIRY` verlangt.
- `withdrawal` nennt jede Maßnahme einer Rücknahme mit Beleg und Frist (`SPEC-102`), auch eine Abmeldung vor dem Ende
  des Grants. Sonst ist es leer. Mit dem Beginn eines neuen Versuchs entfallen die belegten Maßnahmen; offene bleiben.
  Mit dem Ende des Grants übernimmt der Entzug die Maßnahmen (LH-FA-10.a).
- `WITHDRAWN` gilt nach „Unvollständig“ (LH-FA-04.a) und nach `WITHDRAW` (LH-FA-19.a); von dort beginnt PAM neu, solange
  der Grant `ACTIVE` ist. Mit seinem Ende gilt allein `SPEC-102`.

### SPEC-102 — Entzug

```text
Revocation {
  tenantId: TenantId, grantId: UUID, cause: GrantEndReason, startedAt: Instant, dueBy: Instant,
  state: REQUESTED | PARTIAL | UNKNOWN | REVOKED, measures: List<RevocationMeasure>, revokedAt: Instant?,
  escalatedAt: Instant?, acknowledgedBy: ActingPerson?
}
RevocationMeasure {
  kind: PREVENT_NEW | REMOVE_RIGHT | REVOKE_LEASE | TERMINATE_SESSION | END_SURVIVOR | ROTATE | END_PREREQUISITE, reference: Text,
  required: Boolean, notRequiredReason: OTHER_DEMAND | NOTHING_ISSUED | NOT_IN_GRANT | null,
  state: OPEN | CONFIRMED | UNRESOLVED | STATED, dueBy: Instant?, evidence: Text?, confirmedAt: Instant?, code: ErrorCode?
}
```

- Je Grant besteht höchstens ein Entzug. `dueBy` ist `startedAt` zuzüglich `maxRevocationTime`; an einer Maßnahme steht
  es nur, wenn sie aus einer Rücknahme stammt und früher fällig ist.
- `reference` nennt Ressource, Übergabe, Zulassung oder Credential, nie ein Geheimnis. `exposures` in `SPEC-039` nennt
  dieselbe Angabe.
- `STATED` heißt, dass zwei Personen das Ende festgestellt haben (`EXPOSURE_END`). `notRequiredReason` ist genau dann
  gesetzt, wenn `required` falsch ist.
- Wird ein Zugang wieder beobachtet, ist die Maßnahme wieder `OPEN`, und `revokedAt` entfällt.

### SPEC-103 — Zugangssperre

```text
AccessBlock {
  tenantId: TenantId, blockId: UUID, target: BlockTarget, includesEmergency: Boolean, reason: Text,
  blockedBy: Blocker, blockedAt: Instant, state: ACTIVE | LIFTED, liftRequestedBy: ActingPerson?,
  liftedBy: ActingPerson?, liftedAt: Instant?, liftReason: Text?, endedGrants: Set<UUID>,
  assignedPersons: Set<Text>, assignmentUnread: Boolean, declaredNotAssigned: Boolean
}
Blocker = PERSON { person: ActingPerson } | APPLICATION { principal: PrincipalRef }
BlockTarget = PERSON { personId: Text } | WORKLOAD { principal: PrincipalRef } | RESOURCE { resource: ResourceRef }
```

- `includesEmergency` ist bei einer Person immer wahr, bei einer Ressource nur auf ausdrückliche Angabe. Workloads lösen
  keinen Notfall aus.
- Mehrere Sperren desselben Ziels bestehen nebeneinander; jede endet für sich.
- `endedGrants` nennt jeden Grant, den diese Sperre beendet hat oder den eine andere, beim Setzen noch bestehende Sperre
  desselben Ziels beendet hatte. `assignedPersons` nennt, wer beim Sperren einem gesperrten Workload oder dem eines so
  beendeten Grants zugeordnet war. War das nicht lesbar, ist `assignmentUnread` wahr; das Sperren hält es nie auf.
  `declaredNotAssigned` ist die Erklärung beider Personen beim Aufheben (LH-FA-10.a).
- Bildet PAM eine Sperre nach einem Restore nach, übernimmt es aus dem Protokoll (`SPEC-116`) jede dort ausgeschlossene
  Person in `assignedPersons`, auch die Empfänger beendeter Grants. Fehlt der Eintrag oder ist er unvollständig, ist
  `assignmentUnread` wahr.

### SPEC-108 — Nachweis

```text
PamEvidence {
  evidenceId: UUID, tenantId: TenantId, recordType: Text, transition: Text, outcome: EXECUTED | REJECTED,
  code: ErrorCode?, subjectId: Text, actor: EvidenceActor, occurredAt: Instant, recordedAt: Instant, correlationId: Text,
  causedBy: List<UUID>, versions: List<VersionRef>, bindingId: Text?, grantId: UUID?, orders: List<OrderRef>,
  anchor: OWN_EVENT | BLF_EVENT, count: Int, lastAt: Instant?, facts: Map<Text, Text>, secures: List<UUID>, removed: List<UUID>,
  reasonDigest: Text?, nonce: Text
}
EvidenceActor { principal: PrincipalRef, personId: Text?, representedPersonId: Text? }
VersionRef { kind: Text, objectId: Text, version: Long }
OrderRef { resourceId: UUID, desiredVersion: Long?, orderId: UUID? }
```

- `evidenceId` ist eine UUID der Version 8 (RFC 9562) aus den ersten 122 Bits des SHA-256 über alle übrigen Felder in
  der kanonischen Form nach RFC 8785; leere Felder fehlen darin. `nonce` ist zufällig, damit niemand aus der Kennung auf
  den Inhalt schließt.
- Das Ereignis der BLF (`ModuleAuditEvent`) übernimmt `recordType`, `transition`, `outcome`, `code` und `correlationId`;
  `actor` ist `principal`, `recordId` ist `evidenceId`. Bei `BLF_EVENT` gibt es kein eigenes, und `correlationId` nennt
  das der BLF; ein späterer Nachweis mit `OWN_EVENT` nennt ihn in `secures`. `removed` nennt nach Ablauf gelöschte.
- `recordType`, `transition` und `code` bestehen aus Großbuchstaben, Ziffern und Unterstrich, höchstens 64 Zeichen
  (`open-iam:SPEC-446` Nr. 7 c)). Die beiden ersten stammen aus einer festen Liste des Kerns.
- `facts` enthält allein Codes, Zahlen, Zeitpunkte und Kennungen. Eine Begründung steht getrennt; der Nachweis nennt
  ihren Prüfwert, gebildet mit `nonce`.
- `occurredAt` und `recordedAt` weichen nur bei einem Nachtrag voneinander ab. `count` ist 1, außer bei
  zusammengefassten Abweisungen; nur dann steht `lastAt`.

### SPEC-109 — Vorgemerkter Nachweis und Lücke

```text
PendingEvidence {
  tenantId: TenantId, sequence: Long?, kind: MISSING_EVENT | UNSECURED, evidence: PamEvidence, causedBySequence: List<Long>, gapId: UUID?,
  since: Instant
}
PendingRecording {
  tenantId: TenantId, kind: REMOVED | PROTECTIVE, bindingId: Text, resourceId: UUID, demandId: UUID, grantId: UUID?,
  since: Instant
}
RejectionCounter { tenantId: TenantId, principal: PrincipalRef, code: ErrorCode, count: Int, firstAt: Instant, lastAt: Instant }
EvidenceGap {
  tenantId: TenantId, gapId: UUID, kind: MISSING | INVALID, restoreId: Text?, from: Instant, to: Instant?, subjects: List<Text>, cause: ErrorCode,
  state: OPEN | CLOSED, closedBy: List<ActingPerson>, closedAt: Instant?, closeReason: Text?
}
```

- `sequence` steht nur bei `MISSING_EVENT` und zählt je Mandant lückenlos. `UNSECURED` trägt schon seine `evidenceId`
  und braucht keine Reihenfolge.
- `PendingRecording` endet in der Transaktion, die die Aufzeichnung in der BLF schreibt. Bis dahin hält es Erweiterungen
  an derselben Ressource auf. PAM entfernt einen Eintrag nur in der Transaktion, die Nachweis und Ereignis schreibt oder
  die Lücke schließt, die ihn nennt; `recordedAt` und damit `evidenceId` setzt es bei `MISSING_EVENT` dabei.
  `causedBySequence` nennt Auslöser, die selbst noch ausstehen; beim Nachtragen ersetzt PAM sie durch deren
  `evidenceId`, bei einem übersprungenen durch die `gapId` seiner Lücke. `gapId` steht, sobald eine Lücke den Eintrag
  nennt. Allein `MISSING_EVENT` hält Neues im ganzen Mandanten auf. So trägt kein zweiter Prozess ihn doppelt nach.
- `CLOSED` verlangt zwei verschiedene Personen in `closedBy`; allein `MISSING` in `OPEN` hält Neues auf. `INVALID`
  gehört zu `EVIDENCE_INVALID`.
- `restoreId` steht nur bei der Lücke nach einem Restore; je Mandant und `restoreId` gibt es eine. Allein für sie gilt
  die eigene Personenregel (LH-FA-16.a, „Restore“).

### SPEC-110 — Eskalation

```text
PamEscalationChannel { send(message: EscalationMessage): DELIVERED | FAILED }
EscalationPlan { tenantId: TenantId, stages: List<List<EscalationRecipient>>, acknowledgeWithin: Duration }
EscalationRecipient { principal: PrincipalRef, personId: Text?, staffed: Boolean }
Escalation {
  tenantId: TenantId, escalationId: UUID, cause: Text, code: ErrorCode?, deadline: Instant?, subjectId: Text, grantId: UUID?, since: Instant, count: Int,
  stage: Int, stageSince: Instant, deliveries: List<EscalationDelivery>, state: OPEN | ACKNOWLEDGED | ENDED, acknowledgedBy: ActingPerson?, acknowledgedAt: Instant?, endedAt: Instant?
}
EscalationDelivery { messageId: UUID, recipient: PrincipalRef, stage: Int, state: PENDING | DELIVERED | FAILED, at: Instant? }
EscalationMessage { messageId: UUID, escalation: Escalation, recipient: PrincipalRef, allowedSteps: Set<Text> }
```

- Kanal und Plan stellt die Anwendung; den Plan legt der Betreiber fest. Jede Ausnahme und jede Zeitüberschreitung zählt
  als `FAILED`. Eine Wiederholung trägt dieselbe `messageId`. PAM hält jede Zustellung vor dem Senden fest und setzt
  nach einem Neustart fort.
- `ACKNOWLEDGED` wird `maxEscalationTime` nach `acknowledgedAt` wieder `OPEN` mit der ersten Stufe. `ENDED` ist
  endgültig; ein neuer Anlass ist eine neue Meldung.
- `staffed` heißt, dass der Betreiber zusichert, dass hinter dem Empfänger eine besetzte Stelle steht.
  `acknowledgeWithin` ist positiv und nicht größer als `maxEscalationTime`.
- Keine Meldung enthält ein Geheimnis, eine `SecretRef` oder eine Begründung.
- `PamEmergencyNotifier` (`SPEC-085`) bleibt für die Empfänger einer Notfallregel zuständig.

### SPEC-115 — Ergebnis der Kettenprüfung

```text
PamChainReport { submit(tenantId: TenantId, verification: ChainVerification, checkedAt: Instant) }
```

- Die Anwendung übergibt damit jedes Ergebnis, das sie für einen Mandanten aus `AuditVerifier`, `AuditRetention` oder
  dem Bericht der Initialisierung erhält (`open-iam:SPEC-482`). `ChainVerification` ist der Typ der BLF.
- `NOT_EXECUTED` zählt nicht als Prüfung. Ein Befund `MANIPULATION` ist `EVIDENCE_INVALID`.
- Aufrufen darf das nur die Anwendung unter ihrer technischen Identität.

### SPEC-116 — Wiederherstellungsprotokoll

```text
PamRecoveryLog {
  append(entry: RecoveryEntry): STORED | CONFLICT | NOT_STORED
  read(tenantId: TenantId, epoch: Int?, after: Long?, limit: Int): RecoveryPage
  tenants(installationId: Text): Set<TenantId>
  remove(tenantId: TenantId, entryIds: Set<UUID>): REMOVED | NOT_REMOVED
  removeTenant(tenantId: TenantId): REMOVED | NOT_REMOVED
}
RecoveryEntry {
  installationId: Text, tenantId: TenantId, epoch: Int, sequence: Long, entryId: UUID,
  kind: RecoveryKind, objectId: Text, revision: Long, version: Long?,
  transition: OPENED | CONFIRMED | CLOSED | CONSUMED | SET | LIFTED | MARK | FINAL_MARK | EPOCH | COMPLETE,
  occurredAt: Instant, validUntil: Instant?, recipient: SubjectRef?, personIds: Set<Text>, targets: List<RecoveryTarget>,
  facts: Map<Text, Text>, contentDigest: Text?, previousDigest: Text?
}
RecoveryTarget { bindingId: Text, class: Text, resource: ResourceRef?, account: Text?, role: Text? }
RecoveryKind = GRANT | POLICY | MAPPING | RELEASE_POLICY | SESSION_POLICY | ROTATION_POLICY | EMERGENCY_POLICY
             | REVIEW_PLAN | REVIEW | HANDOVER | ADMISSION | CREDENTIAL | BLOCK | EMERGENCY_USE | INSTANCE | BINDING
             | ADOPTION | STATEMENT | EVIDENCE_GAP | EVIDENCE_FINDING | LOG
RecoveryPage { entries: List<RecoveryEntry>, complete: Boolean }
```

- Den Vertrag setzt die Anwendung um. `STORED` heißt dauerhaft gespeichert; jede Ausnahme und jede Zeitüberschreitung
  zählt als `NOT_STORED`. Ein zweites `append` mit derselben `entryId` ändert nichts. `CONFLICT` heißt, dass Abschnitt
  und Nummer schon einen anderen Eintrag tragen; PAM vergleicht dann sofort (LH-FA-17.a, „Restore erkennen“).
- Lesen und entfernen darf allein PAM und, mit eigener Berechtigung und festgehalten, der Betreiber. Übertragung und
  Ablage sind verschlüsselt.
- `sequence` zählt je Mandant und `epoch` ab 1 lückenlos, `previousDigest` ist der Prüfwert des vorigen Eintrags. Ein
  einzeln entfernter Eintrag hinterlässt Nummer und Prüfwert, ein ganz entfernter Mandant nichts. Ein neuer Abschnitt
  trägt die Nummer nach der höchsten, die das Protokoll oder der eigene Stand kennt.
- `revision` steigt je Gegenstand mit jeder Änderung in deren Transaktion. Zuerst entscheidet der jüngere Abschnitt,
  darin die höchste `revision`, gleich in welcher Reihenfolge Einträge ankommen. `CLOSED` und `CONSUMED` sind endgültig.
  `version` ist die Fassung des Gegenstands, wenn er eine hat.
- `contentDigest` ist der SHA-256 über den geltenden Inhalt des Gegenstands in der kanonischen Form nach RFC 8785.
  `facts` enthält allein Codes, Zahlen, Zeitpunkte und Kennungen.
- `MARK` sagt in `occurredAt`, bis zu welchem Zeitpunkt alles übertragen ist, `FINAL_MARK`, dass während eines
  Abschlusses alles bis dahin Festgehaltene übertragen ist; es gilt die letzte. `EPOCH` beginnt einen Abschnitt,
  `COMPLETE` vermerkt ihn als vollständig; alle vier haben `kind = LOG`.
- Ein Übergang bei einer Nachfolge (LH-FA-17.a) ist `SET` mit der nächsten `revision`. Er ersetzt Teile und Prüfwert,
  bestätigt den Gegenstand aber nicht.
- `targets` nennt jeden Teil des Gegenstands, bei einem Grant in `account` auch das Konto des Empfängers (`accounts`,
  `SPEC-090`). `personIds` nennt Begünstigte und Gesperrte, soweit ein Abgleich sie braucht, bei einer Zugangssperre
  auch die Empfänger der Grants aus `endedGrants` und `assignedPersons` (`SPEC-103`); `facts` sagt dort, ob
  `assignmentUnread` gilt.

### SPEC-117 — Vormerkung und Vergleich

```text
RecoveryOutbox {
  tenantId: TenantId, entryId: UUID, entry: RecoveryEntry, committedAt: Instant,
  epoch: Int?, sequence: Long?, sentAt: Instant?
}
RecoveryDeclaration { restoreId: Text, stoppedAfterFinalMark: Boolean, declaredBy: Text }
RecoveryCheck {
  tenantId: TenantId, checkId: UUID, startedAt: Instant, endedAt: Instant?, restoreId: Text?,
  declaration: RecoveryDeclaration?,
  result: MATCHED | RESTORE_UNDECLARED | LOG_INVALID | BOTH | LOG_UNAVAILABLE | null, confirmedBy: List<ActingPerson>
}
RecoveryDecision {
  tenantId: TenantId, restoreId: Text, kind: RecoveryKind, objectId: Text,
  finding: PROVEN | NOT_COVERED | CLOSED | UNPROVEN | LOST, evidence: Text?, statedBy: ActingPerson?, confirmedBy: ActingPerson?,
  outcome: KEPT | ENDED | REBUILT | null, declaredNotBenefiting: Boolean
}
```

- Abschnitt und Nummer vergibt PAM erst beim Übertragen, in eigener Transaktion und vor dem Senden. Deshalb kennt der
  eigene Stand jede Nummer, die im Protokoll stehen kann. Je Mandant überträgt zu jeder Zeit ein Prozess; nach einem
  Absturz wiederholt ein anderer denselben Eintrag mit derselben Nummer.
- Eine Vormerkung des wiederhergestellten Stands verwirft PAM mit dem neuen Abschnitt, wenn das Protokoll ihre `entryId`
  schon kennt; jede andere überträgt es darin mit neuer Nummer.
- Eine Marke schreibt PAM nur, wenn jede bis zu ihrem Zeitpunkt festgeschriebene Vormerkung übertragen ist, und
  mindestens zweimal je `maxRecoveryLogDelay`.
- `RecoveryDeclaration` übergibt der Betreiber beim Start zusammen mit `RestoreNotice`. Fehlt sie, ist der Zeitraum bis
  zum Ausfall nicht gedeckt.
- `restoreId` nennt den angegebenen Restore, auch wenn `declaration` fehlt. `BOTH` hat ohne `restoreId` die Folge von
  `RESTORE_UNDECLARED`; nach der Angabe belegt das Protokoll keine Geltung (LH-FA-17.a).
- `declaredNotBenefiting` ist die Erklärung der bestätigenden Person nach LH-FA-17.a, „Personen“.
- `KEPT` verlangt bei `NOT_COVERED` für einen Grant `statedBy`, für Bindung und Adapterinstanz wie bei `UNPROVEN` beide
  Personen und `evidence`; für die übrigen Regeln tritt die neue Freigabe an seine Stelle. Bei `HANDOVER` und
  `ADMISSION` ist `KEPT` nie zulässig. `REBUILT` steht für Nachgebildetes.

### SPEC-122 — Konten eines Empfängers im Ziel

Setzt die einbettende Anwendung um; der Vertrag liest allein.

```text
PamTargetAccounts {
  accountsOf(tenantId: TenantId, subject: SubjectRef, bindingId: Text): AccountsResult
  ownerOf(tenantId: TenantId, bindingId: Text, accountKey: Text): OwnerResult
}
AccountsResult = ACCOUNTS { accountKeys: Set<Text> } | UNREADABLE { code: ErrorCode }
OwnerResult = OWNER { subject: SubjectRef } | NOT_ASSIGNED | AMBIGUOUS | UNREADABLE { code: ErrorCode }
```

- `accountKey` ist die stabile Kennung des Kontos im Ziel, nie sein Anzeigename. Für eine Klasse, die
  `stableAccountKeys` im Profil (`SPEC-001`) nicht nennt, gilt die Zuordnung als nicht lesbar. Das zählt, wenn PAM ein
  Konto festhält. Für ein schon festgehaltenes Konto fragt PAM `accountsOf` und `ownerOf` weiter, auch wenn das Profil
  der alten Bindung nicht mehr vorliegt.
- Leere `accountKeys` heißen, dass die maßgebliche Quelle erreichbar ist und kein Konto führt. Jeder Zweifel, jede
  Ausnahme und jede Zeitüberschreitung ist `UNREADABLE`.
- PAM fragt bei jeder Prüfung neu. Ohne den Vertrag bleibt die Komposition betriebsbereit; Teile `PROVISIONED` für
  Konten des Empfängers und `RIGHTS_BOUNDED` sind dann nicht möglich, und jedes gelesene Konto gilt als nicht
  zugeordnet.

### SPEC-123 — Rechteabfrage

Liefert ein Adapter mit `RIGHTS_OBSERVATION`. Sie ändert nichts.

```text
PamRightsReader { read(call: RightsCall): RightsResult }
RightsCall {
  instance: InstanceView, secrets: SecretRef, scope: BindingScope, class: Text, query: RightsQuery, cursor: Text?, deadline: Instant
}
RightsQuery = EFFECTIVE { accountKeys: Set<Text>, roles: Set<Text> } | LIST | OWN_ACCOUNT { classes: List<ResourceClass> }
RightsResult = PAGE { accounts: List<AccountView>, rights: List<EffectiveRight>, nextCursor: Text?, complete: Boolean, limits: List<RightsLimit> }
             | OWN { rights: WITHIN | WIDER { rights: Set<Text> } | UNDETERMINED }
             | UNREADABLE { code: ErrorCode }
AccountView { accountKey: Text, resourceKey: Text?, state: ACTIVE | DISABLED | UNDETERMINED }
EffectiveRight {
  holder: Text, holderKind: ACCOUNT | ROLE | GROUP, right: Text, resource: ResourceRef?, path: List<PathStep>,
  use: HELD | OBTAINABLE, validUntil: Instant?
}
PathStep { kind: DIRECT | GROUP | ROLE_ASSUMPTION | DELEGATION | SELF_GRANT | OTHER, via: Text? }
RightsLimit { kind: Text, path: Text?, reason: ErrorCode }
RightsDecl { class: Text, known: Set<Text>, privileged: Set<Text>, paths: Set<Text>, uncovered: Set<Text> }
```

- `RightsDecl` steht im Profil (`SPEC-001`), je Klasse höchstens eine. `known` nennt jeden Namen eines Rechts, den der
  Adapter liefern kann, `privileged` daraus die Rechte, die als privilegiert gelten; wer die Bindung freigibt, sieht
  sie. `uncovered` nennt jeden Weg, den das Produkt kennt und der Adapter nicht liest.
- `right` nutzt dieselben Namen wie `conveys` (`SPEC-088`). Ohne `resource` gilt das Recht im ganzen Bereich.
  `OBTAINABLE` ist ein Recht, das der Inhaber sich selbst verschaffen kann; es zählt wie `HELD`.
- Die Operationen heißen `EFFECTIVE` und `LIST`. `EFFECTIVE` liefert jedes Recht aus `privileged` der genannten Inhaber;
  `roles` nennt Rollen und Gruppen, auch ohne Mitglied. `LIST` liefert jedes Konto und jedes Recht aus `privileged` im
  Bereich, auch fremde.
- `OWN_ACCOUNT` ist eine freiwillige dritte Operation und fragt nach dem Konto, mit dem der Adapter über `secrets`
  arbeitet: ob seine Rechte im Ziel über `scope` und die Klassen und Felder in `classes` hinausreichen, auch an Objekten
  außerhalb jeder Klasse der Bindung. Kennt der Adapter ein weiter reichendes Recht, ist die Antwort `WIDER`; kann er
  sonst nicht alle Rechte des Kontos lesen, `UNDETERMINED`. Nur diese Operation ergibt `OWN`. Ohne zählenden Nachweis
  für sie und bei `UNREADABLE` gilt das Ergebnis als `UNDETERMINED`. Für `RIGHTS_BOUNDED` und Bestandslauf zählt sie
  nicht.
- Tragen zwei Konten denselben `resourceKey`, ist dieser für LH-FA-01.a mehrdeutig (`RESOURCE_IDENTITY_AMBIGUOUS`).
- Vollständig ist eine Antwort nur, wenn jede Seite gelesen, die letzte `complete = true` und `limits` leer ist.
- Der Nachweis belegt je Weg mindestens: direktes Recht, verschachtelte Gruppe, übernommene Rolle, Delegation, ein
  Konto, das sich selbst Rechte geben kann, eine nicht lesbare Seite und ein fehlendes Leserecht des Adapters.

### SPEC-124 — Bestandslauf und Befund

```text
PamInventory {
  tenantId: TenantId, runId: UUID, bindingId: Text, startedAt: Instant, endedAt: Instant?,
  sources: List<InventorySource>, state: RUNNING | COMPLETE | INCOMPLETE, orderedBy: ActingPerson?
}
InventorySource { class: Text, kind: BLF | RIGHTS | LEASES | SESSIONS | CREDENTIALS, state: COMPLETE | INCOMPLETE | NOT_AVAILABLE, code: ErrorCode?, withheld: Int? }
RightsFinding {
  tenantId: TenantId, findingId: UUID, bindingId: Text, class: Text, kind: MISSING | EXPIRED | EXCESSIVE | FOREIGN | UNOBSERVABLE,
  holder: Text?, holderKind: ACCOUNT | ROLE | GROUP | null, resource: ResourceRef?, right: Text?, path: List<PathStep>,
  owner: SubjectRef?, grantIds: Set<UUID>,
  firstSeen: Instant, lastSeen: Instant, state: OPEN | ACCEPTED | CLOSED,
  acceptedBy: ActingPerson?, acceptReason: Text?, acceptedUntil: Instant?, declaredNotBenefiting: Boolean, closedAt: Instant?
}
```

- Je Bindung, Klasse, Inhaber, Recht, Ressource und Weg ist höchstens ein Befund nicht `CLOSED`. Für verwaltete
  Ressourcen der BLF führt PAM die Abweichung allein als `DriftRecord` (`SPEC-030`).
- `COMPLETE` verlangt, dass keine Quelle `INCOMPLETE` ist. `NOT_AVAILABLE` heißt, dass der Adapter die Quelle nicht
  anbietet; das ist je Klasse ein Befund `UNOBSERVABLE`.
- `withheld` zeigt PAM als Zahl nicht einzeln genannter Objekte an. Ein Befund `UNOBSERVABLE` ist sie nur, wenn für die
  Klasse keine vollständige Rechteabfrage vorliegt.
- Mit `acceptedUntil` wird der Befund wieder `OPEN`. `declaredNotBenefiting` ist die Erklärung nach LH-FA-14.a,
  „Personen“. Namen von Konten und Rechten stehen in keinem Audit-Ereignis, Fehler, Log, Trace und Metrikwert.

### SPEC-130 — Voraussetzung außerhalb von PAM

Setzt die einbettende Anwendung je Quelle um; sie übersetzt in den Vertrag der anderen Fachdomäne.

```text
PamPrerequisiteSource {
  sourceId: Text, observationInterval: Duration
  require(need: PrerequisiteNeed): NeedResult
  release(tenantId: TenantId, needId: UUID): NeedResult
  status(tenantId: TenantId, needId: UUID): PrerequisiteStatus
  needs(tenantId: TenantId): NeedsResult
}
PrerequisiteDecl {
  name: Text, sourceId: Text, reference: Text, maxAge: Duration, onLost: END | WITHDRAW | KEEP_ESCALATED,
  required: Boolean
}
PrerequisiteNeed {
  tenantId: TenantId, needId: UUID, grantId: UUID, reference: Text, requiredAt: Instant, recipient: SubjectRef, resources: Set<ResourceRef>,
  notBefore: Instant, notAfter: Instant
}
NeedResult = ACCEPTED | REJECTED { code: ErrorCode } | UNKNOWN
PrerequisiteStatus {
  state: PENDING | PARTIAL | CONFIRMED | FAILED | LOST | ENDING | RETAINED | ENDED | UNKNOWN,
  observedAt: Instant?, code: ErrorCode?
}
NeedsResult = NEEDS { needs: List<KnownNeed> } | UNREADABLE { code: ErrorCode }
KnownNeed { needId: UUID, grantId: UUID, reference: Text, requiredAt: Instant, released: Boolean }
```

- `observationInterval` ist positiv und sagt, wie alt eine Beobachtung bei dieser Quelle höchstens wird, bevor sie im
  Ziel neu liest. Eine Abfrage durch PAM löst kein Lesen aus.
- `reference` bezeichnet, was die andere Domäne bereitstellen soll, in deren Begriffen. PAM deutet es nicht. Es enthält
  kein Geheimnis und keinen ausführbaren Ausdruck.
- `CONFIRMED` heißt, dass die andere Domäne die Wirkung im Ziel nachgelesen hat, `observedAt` wann. Fehlt der Zeitpunkt,
  liegt er in der Zukunft oder ist er älter als `maxAge`, zählt die Antwort als `UNKNOWN`. Eine Freigabe, deren
  Umsetzung aussteht oder nur zum Teil wirkt, ist nicht `CONFIRMED`.
- `LOST` heißt, dass eine bestätigte Voraussetzung nachweislich nicht mehr besteht; nach einer Bestätigung zählen auch
  `FAILED` und `ENDED` so, nicht aber `PENDING` und `PARTIAL`. Weiß die Quelle, dass die Wirkung fehlt, meldet sie
  `LOST`.
- `RETAINED` heißt, dass der Bedarf von PAM beendet ist und das Bereitgestellte allein wegen eines anderen Bedarfs
  besteht.
- Jede Ausnahme und jede Zeitüberschreitung ist `UNKNOWN`. PAM wiederholt dann mit derselben `needId`. Für einen
  abgemeldeten Bedarf bewirkt ein verspätetes `require` nichts.
- `release` nimmt auch eine unbekannte Kennung an und merkt sie sich. Weiß die andere Domäne sicher, dass zu ihr nichts
  besteht, antwortet `status` mit `ENDED`, sonst mit `UNKNOWN`. `REJECTED` bei `release` zählt als offen.
- Die Anwendung ruft bei einer Änderung `changed(tenantId, needId)` von PAM auf. `maxAge` ist positiv. `required` ist
  nur in einer Notfallregel wählbar, in einer Abbildung immer wahr.

### SPEC-131 — Gesamtstatus eines Zugangs

```text
AccessStatus {
  tenantId: TenantId, grantId: UUID, state: REQUESTED | PARTIAL | READY | WITHDRAWAL_PENDING | WITHDRAWN,
  parts: List<PartState>, prerequisites: List<PrerequisiteView>, ownRevocation: REQUESTED | PARTIAL | UNKNOWN | REVOKED | null,
  openWithdrawal: List<RevocationMeasure>, unknown: Set<Text>, code: ErrorCode?, asOf: Instant
}
PrerequisiteView { name: Text, needId: UUID, status: PrerequisiteStatus, action: END | WITHDRAW | KEEP_ESCALATED | null }
```

- PAM bildet ihn nach LH-FA-19.a, „Gesamtstatus“. `ownRevocation` ist der Entzug ohne die Maßnahmen `END_PREREQUISITE`,
  `action` die ausgelöste Maßnahme.
- `unknown` nennt jeden Teil und jede Voraussetzung mit unbekanntem Stand. Der Empfänger sieht von einer Voraussetzung
  nur `name` und `state`.

### SPEC-135 — Authentisierter Kontext

Jeder Aufruf der Anwendung trägt ihn; PAM bildet daraus `ActingPerson` (`SPEC-034`) und `SubjectRef` (`SPEC-089`).

```text
CallerContext {
  security: SecurityContext, personId: Text?, representedPersonId: Text?, method: Text, validUntil: Instant?
}
```

- `SecurityContext` ist der Typ der BLF (`open-iam:SPEC-042`); sein `proof` nennt Verfahren, Prüfzeitpunkt, Ende und
  Bindung des Nachweises (`open-iam:SPEC-547`). Mandant und `PrincipalRef` stammen allein daraus.
- `personId` ist gesetzt, wenn eine Person handelt, sonst handelt ein technischer Dienst. `method` und `authenticatedAt`
  aus `SecurityContext` misst PAM an `AuthenticationRequirement` (`SPEC-077`).
- Bei einem technischen Dienst sind `proof` und `validUntil` Pflicht, außer bei der Identität der Anwendung selbst
  (LH-FA-01.a, „Subjekte“); `validUntil` ist nicht später als das Ende in `proof`. Eine Wirkung, die der Dienst
  anfordert, beginnt nur davor.
- Ein Kontext mit einem Zeitpunkt in der Zukunft oder ohne Mandanten ist ungültig (`SUBJECT_PROOF_INVALID`). PAM
  speichert ihn nicht; Nachweise nennen Verfahren und Zeitpunkt der Anmeldung und, wenn es sie gibt, `evidenceRef`.

**Grenze:** Dass der Kontext echt ist, verantwortet die Anwendung. PAM prüft Vollständigkeit, Zeit und Übereinstimmung
mit dem Vorgang.

### SPEC-136 — Registrierte Ressource

```text
RegisteredResource {
  tenantId: TenantId, registrationId: UUID, assetId: UUID, resource: ResourceRef, kind: ACCOUNT | ROLE | GROUP | OTHER,
  targetIdentity: Text?, identitySource: BLF | PREVIEW | RIGHTS | IDENTIFY | null, readAt: Instant?,
  state: VERIFIED | UNVERIFIED | CHANGED | ABSENT | ENDED, observedIdentity: Text?, changedAt: Instant?, decisions: List<IdentityDecision>,
  registeredBy: ActingPerson?, registeredAt: Instant, endedBy: ActingPerson?, endedAt: Instant?
}
IdentityDecision { newIdentity: Text?, verdict: SAME | OTHER, decidedBy: ActingPerson, decidedAt: Instant, declaredNotBenefiting: Boolean }
```

- `assetId` ist die fachliche Kennung. Mehrere Registrierungen dürfen sie teilen, höchstens eine nicht beendete je
  Bindung und Klasse. Je `resource` besteht höchstens eine nicht beendete Registrierung.
- `targetIdentity` ist die stabile Kennung wie in `SPEC-036` und fehlt nur bei `UNVERIFIED`. `observedIdentity` nennt
  bei `CHANGED` die abweichende. Einer begünstigten Person zeigt PAM beide Werte nicht.
- `declaredNotBenefiting` hat dieselbe Bedeutung wie in `SPEC-039`; bei nicht lesbarer Zuordnung ist damit nur `OTHER`
  zulässig.
- `registeredBy` fehlt, wenn PAM selbst registriert hat. Eine Entscheidung wirkt, wenn zwei verschiedene Personen
  dasselbe `verdict` zu derselben `newIdentity` abgegeben haben, beide nach `changedAt`, dem Zeitpunkt, zu dem PAM die
  jetzige Abweichung festgestellt hat.

### SPEC-142 — Zeitquelle

```text
PamTimeStatusSource { read(): TimeStatus }
TimeStatus = KNOWN { maxDeviation: Duration, checkedAt: Instant } | UNKNOWN { code: ErrorCode }
ClockReport { tenantId: TenantId, processId: UUID, renewal: Long }
```

- Die Anwendung setzt sie genau einmal je Komposition um, etwa über den Zeitdienst des Betriebssystems. `maxDeviation`
  ist die größte mögliche Abweichung der Uhr des Prozesses von der maßgeblichen Zeit, nie ein Schätzwert.
- Keine Antwort nach 3 Sekunden, eine Ausnahme oder ein `checkedAt`, das älter als 5 Minuten ist oder um mehr als
  `maxClockSkew` in der Zukunft liegt, gilt als `UNKNOWN`.
- Jeder Prozess fragt für sich. Ist seine Zeitlage unklar, beginnt er sofort nichts Neues. Meldet die Quelle eine zu
  große Abweichung oder ist die Uhr zurückgesprungen, setzt er zugleich `CLOCK_SKEW_EXCEEDED` an allen Bindungen; bei
  `UNKNOWN` fragt er nach 10 Sekunden erneut und setzt sie erst, wenn auch das `UNKNOWN` ergibt. Solange die Lage unklar
  ist, erneuert er seine Meldung (`ClockReport`) mindestens einmal je Minute.
- Sperre und Meldung setzt er je Mandant in derselben Transaktion. In einem Mandanten endet die Sperre, wenn dort keine
  Meldung mehr besteht. Eine Meldung endet, wenn ihr Prozess wieder eine zulässige Abweichung liest oder geordnet endet.
  Hat sie sich 5 Minuten lang nicht geändert, entfernt sie ein Prozess mit klarer Zeitlage; er misst das mit eigener
  laufender Uhr, nicht an einem gespeicherten Zeitpunkt.

### SPEC-143 — Betriebssicht

```text
PamOperationsView { read(tenantId: TenantId, filter: OperationsFilter, cursor: Text?): OperationsPage }
OperationsFilter { kinds: Set<OperationKind>, bindingId: Text?, grantId: UUID? }
OperationsPage { items: List<OperationItem>, limits: List<LimitState>, nextCursor: Text?, asOf: Instant }
OperationItem {
  kind: OperationKind, subjectId: Text, bindingId: Text?, grantIds: Set<UUID>, state: Text, code: ErrorCode?, since: Instant,
  dueBy: Instant?, names: List<Text>?, allowedSteps: Set<Text>
}
OperationKind = PROVISIONING | REVOCATION | EXPOSURE | CREDENTIAL_CHANGE | RELEASE | SESSION | EMERGENCY | INVENTORY
              | BINDING_HOLD | EVIDENCE | ESCALATION | PREREQUISITE | TAKEOVER | APPROVAL | DRIFT
              | RESOURCE_IDENTITY | REVIEW
LimitState { limit: Text, allowed: Text, measured: Text?, exceededSince: Instant? }
```

- `allowedSteps` nennt nur Schritte, die der anfragenden Person erlaubt sind (LH-FA-16.a, „Betriebssteuerung“). `names`
  nennt betroffene Konten und Rechte im Ziel und fehlt ohne die Berechtigung für den Bestand (LH-FA-14.a). `limits`
  nennt nur Grenzen je Mandant; `measured` ist leer, wenn PAM den Wert noch nicht ermittelt hat, nie 0.
- Die Sicht liest allein und ändert nichts. Ansehen hält PAM nicht einzeln fest, eine Abweisung schon.

### SPEC-144 — Messung einer Grenze

```text
MeasureStart { tenantId: TenantId, limit: Text, subjectId: Text, since: Instant }
WorkMark { tenantId: TenantId, completedAt: Instant }
PamOperatorNotice { report(limit: Text, processId: UUID, allowed: Text, measured: Text, since: Instant, ended: Boolean) }
```

- `MeasureStart` für `maxStartDelay` entsteht in der Transaktion, die den Anlass festhält, bei einem Ablauf mit `since`
  gleich dem Ende des Grants. Er endet mit der Transaktion, die die erste nötige Maßnahme erteilt oder feststellt, dass
  keine nötig ist oder jede nötige noch auf eine Voraussetzung wartet, die ihr Abschnitt nennt, etwa auf andere Grants
  (LH-FA-07.a). `PREVENT_NEW` zählt dabei nur, wenn eine offene Zulassung zurückzuziehen ist. Je `limit` und `subjectId`
  gibt es höchstens einen; `since` ändert sich nur nach einem Restore.
- `WorkMark` schreibt der Prozess nach jedem vollständigen Durchlauf der Entzüge im Mandanten, auch ohne Fund. Der
  nächste Durchlauf vergleicht ihn mit `maxOutage`.
- `maxResponseTime` misst jeder Prozess für sich; eine Überschreitung zählt, wenn in einem Zeitraum von 5 Minuten mehr
  als einer von hundert Aufrufen darüber liegt.
- Zahlen des Lastprofils ermittelt PAM mindestens einmal je Minute.
- `PamOperatorNotice` setzt die Anwendung genau einmal je Komposition um; sonst ist diese nicht betriebsbereit
  (`PORT_NOT_CONFIGURED`). Jeder Prozess meldet, was er selbst feststellt: den Beginn einer Überschreitung, solange sie
  besteht je Minute erneut, und ihr Ende. Keine Antwort nach 3 Sekunden oder eine Ausnahme gilt als gescheitert; die
  nächste Meldung folgt nach einer Minute, auch die eines Endes.
- `limit` nennt bei `loadProfile` die einzelne Größe, etwa `loadProfile.activeGrants`; jede beginnt und endet für sich.
- Beginn und Ende gelten allein für den genannten Prozess; bei `loadProfile` melden mehrere denselben Bestand. Bleibt
  seine Meldung 5 Minuten aus, etwa nach einem Absturz, gilt sie als beendet. Die Anwenderdokumentation nennt beides.
  PAM hält diese Überschreitungen nicht in einem Datensatz fest, weil es keine Daten der ganzen Installation speichert.
- Wer reagiert, regelt der Betreiber; Stufen und Entgegennehmen gibt es hier nicht. Die Meldung nennt keinen Mandanten.

## 3. Defaults und Konstanten

Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.

### SPEC-146 — Grenzwerte und Lastprofil für ein Release

Gegen diese Werte prüft Open PAM jedes Release mit simulierten Zielen (LH-QA-10). Sie sind geschätzt und keine
Voreinstellung von `OperatingLimits`.

| Grenze | Wert |
|---|---|
| `maxStartDelay` | 1 min |
| `maxRevocationTime` | 5 min |
| `maxEscalationTime` | 5 min |
| `maxResponseTime` | 2 s |
| `maxOutage` | 15 min |
| `maxClockSkew` | 5 s |

| Größe im Lastprofil | Wert |
|---|---|
| Mandanten | 10 |
| Bindungen | 50, mit 3 Adaptern |
| Laufende Grants | 2.000 |
| Zugleich ablaufende Grants | 500 |
| Dauerlast | 120 Vorgänge je Minute |
| Spitzenlast | 600 Vorgänge je Minute für 10 min |
| Prozesse | 2 |

Ein Vorgang ist ein Antrag, eine Entscheidung, eine Bereitstellung, eine Herausgabe, eine Sitzung, ein Wechsel oder ein
Entzug. Wie lange ein simuliertes Ziel antwortet und welcher Teil ausfällt, nennt der Nachweis.

## 4. Fehler-Codes und Logging-Felder

Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).

Die Codes ergänzen die der BLF-Provisionierung (`open-iam:SPEC-681`). Jede Abweisung und jede Freigabesperre wird
auditiert, ohne Konfigurationswerte und Zugangsdaten.

| ID | Code | Bedingung | Aktion |
|---|---|---|---|
| `SPEC-007` | `PAM_ADAPTER_DUPLICATE` | Kennung mehrfach, außer nach LH-FA-18.a, Schritt 1 | Nicht betriebsbereit |
| `SPEC-008` | `PAM_ADAPTER_NOT_APPROVED` | Keine gültige Adapterfreigabe (`SPEC-004`) | Kein Aufruf, keine Freigabe; Freigabesperre |
| `SPEC-009` | `PAM_CONTRACT_INCOMPATIBLE` | Profil fehlt, ungültig oder unverträglich | Adapter nicht eingebunden |
| `SPEC-010` | `PAM_INSTANCE_MISMATCH` | Adapterinstanz fehlt, unbekannt, mandantenfremd oder Zugang oder Endpunkt passt nicht zu ihr (`SPEC-005`) | Keine Freigabe; im Betrieb Freigabesperre |
| `SPEC-011` | `CAPABILITY_NOT_DECLARED` | Verlangte Fähigkeit fehlt im Profil | Keine Freigabe |
| `SPEC-012` | `CAPABILITY_NOT_EVIDENCED` | Kein zählender Nachweis (`SPEC-006`) | Keine Freigabe; im Betrieb Freigabesperre |
| `SPEC-013` | `TARGET_ENVIRONMENT_CHANGED` | Umgebung weicht von der freigegebenen ab | Freigabesperre |
| `SPEC-014` | `TARGET_ENVIRONMENT_UNREADABLE` | Umgebung aus unbekannter Ursache nicht lesbar | Keine Freigabe, Sperre |
| `SPEC-015` | `TARGET_INSTANCE_UNAVAILABLE` | Zielinstanz ausgefallen | Keine Freigabe, Sperre |
| `SPEC-016` | `ADAPTER_INSTANCE_UNAVAILABLE` | Ziel weist die Adapterinstanz ab | Keine Freigabe, Sperre |
| `SPEC-019` | `ADAPTER_INSTANCE_CHANGED` | Instanz gesperrt oder Zugangsdaten geändert | Freigabesperre |
| `SPEC-020` | `TARGET_ENVIRONMENT_STALE` | Lesung fehlt seit dem Start oder ist zu alt | Freigabesperre |
| `SPEC-021` | `GRANT_CONDITION_NOT_ENFORCED` | Bindung belegt eine Bedingung des Grants nicht | Grant abgewiesen |
| `SPEC-022` | `CAPABILITY_RESTRICTED` | Vorgabe verletzt eine Einschränkung (`SPEC-001`) | Vorgabe abgewiesen |
| `SPEC-023` | `OPERATING_LIMITS_MISSING` | Betriebsgrenzen unvollständig (`SPEC-018`) | Keine Freigabe, Sperre |
| `SPEC-025` | `PAM_ADAPTER_BLOCKED` | Adaptersperre ist offen (`SPEC-024`) | Kein Aufruf, keine Freigabe; Freigabesperre |
| `SPEC-026` | `BINDING_RETIRING` | Ablösung der Bindung begonnen | Freigabesperre |
| `SPEC-027` | `BINDING_REVALIDATION` | Erneute Freigabe oder Übernahme, Grants noch nicht geprüft | Freigabesperre |
| `SPEC-028` | `DRIFT_UNRESOLVED` | Abweichung ist gemeldet und nicht beseitigt (`SPEC-030`) | Meldung und Eskalation |
| `SPEC-029` | `CLOCK_SKEW_EXCEEDED` | Zeitabweichung zu groß oder nicht bestimmbar | Keine Freigabe, Sperre |
| `SPEC-031` | `REMOVAL_GRANTS_ACCESS` | Kein Nachweis, dass ein Entzug nichts öffnet (LH-FA-18.a, Schritt 4) | Keine Vorlage |
| `SPEC-032` | `ADAPTER_ARTIFACT_CHANGED` | Artefakt weicht bei gleicher Version vom freigegebenen ab | Freigabesperre |
| `SPEC-033` | `RESTORE_UNVERIFIED` | Abgleich nach einem Restore steht aus | Freigabesperre |
| `SPEC-035` | `APPROVAL_REQUEST_STALE` | Inhalt des Freigabe- oder Übernahmeantrags stimmt nicht mehr (`SPEC-034`, `SPEC-037`) | Keine Freigabe, neuer Antrag |
| `SPEC-038` | `PAM_ADMISSION_UNAVAILABLE` | Adapterquelle nicht lesbar (`SPEC-024`) | Keine Erweiterung, keine Freigabe; Freigabesperre |
| `SPEC-040` | `PAM_ADAPTER_UNUSABLE` | Adapter lässt sich nicht erzeugen oder weicht von seiner Beschreibung ab (`SPEC-001`) | Kein Aufruf, keine Freigabe; Freigabesperre |
| `SPEC-046` | `CREDENTIAL_ROTATION_UNRESOLVED` | Ausgang eines Wechsels ungeklärt (LH-FA-07.a) | Kein weiterer Schreibaufruf; Eskalation |
| `SPEC-047` | `CREDENTIAL_ROTATION_OVERDUE` | Wechsel nicht fristgerecht abgeschlossen (`SPEC-044`, `SPEC-018`) | Meldung und Eskalation |
| `SPEC-048` | `CREDENTIAL_STATE_UNKNOWN` | Geltende Generation nicht belegt oder Speicher weicht ab (`SPEC-042`, `SPEC-051`) | Keine Herausgabe; neuer Wechsel nur auf Anordnung oder bei Verdacht; Eskalation |
| `SPEC-049` | `CREDENTIAL_STORE_UNAVAILABLE` | Credential-Speicher nicht erreichbar oder weist ab (`SPEC-042`) | Kein Schreibaufruf ins Ziel |
| `SPEC-050` | `CREDENTIAL_IDENTITY_MISMATCH` | Konto trägt eine andere Kennung oder ist das des Adapters (`SPEC-043`) | Wechsel abgewiesen; Meldung |
| `SPEC-057` | `CREDENTIAL_RELEASE_DENIED` | Kein gültiger Grant, falscher Empfänger, Anmeldung, Workload-Nachweis oder Regel genügt nicht (LH-FA-06.a) | Keine Herausgabe |
| `SPEC-058` | `CREDENTIAL_HANDOVER_CONSUMED` | Übergabe ist verbraucht (`SPEC-054`) | Kein weiterer Wert; neue Übergabe nur nach „Erneute Herausgabe“ |
| `SPEC-059` | `CREDENTIAL_HANDOVER_UNCONFIRMED` | Zustellung nicht bestätigt (`SPEC-055`) | Wert gilt als bekannt; Ersatz nur mit Genehmigung; Lease wird widerrufen |
| `SPEC-060` | `CREDENTIAL_ISSUE_UNRESOLVED` | Ausgang einer dynamischen Ausgabe ungeklärt (LH-FA-06.a) | Keine erneute Ausgabe; Klärung und Eskalation |
| `SPEC-061` | `CREDENTIAL_IN_USE` | Ein anderer kann den Wert kennen (`EXCLUSIVE`) | Keine Herausgabe bis zum abgeschlossenen Wechsel |
| `SPEC-062` | `CREDENTIAL_LEASE_MISSING` | Lease ist nicht mehr beobachtbar | Keine neue Ausgabe; Exposition bleibt, Eskalation |
| `SPEC-064` | `WORKLOAD_ASSIGNMENT_UNREADABLE` | Zuordnung eines Workloads nicht lesbar (`SPEC-063`) und die Handlung kann Zugang ermöglichen oder verlängern (LH-FA-18.a) | Handlung abgewiesen; Meldung |
| `SPEC-069` | `SESSION_DENIED` | Kein gültiger Grant, falscher Empfänger, Anmeldung, Nachweis, Regel oder Anzahl genügt nicht (LH-FA-08.a) | Keine Zulassung |
| `SPEC-070` | `SESSION_ADMISSION_UNRESOLVED` | Ausgang einer Zulassung ungeklärt (LH-FA-08.a) | Keine erneute Zulassung; Klärung und Eskalation |
| `SPEC-071` | `SESSION_RECORDING_LOST` | Verlangte Aufzeichnung ausgefallen oder nicht bestimmbar | Keine neue Zulassung mit Aufzeichnung; laufende Sitzungen nach der Regel; Eskalation |
| `SPEC-072` | `SESSION_PATH_NOT_EXCLUSIVE` | Verlangter alleiniger Weg nicht belegt (LH-FA-08.a) | Keine Zulassung; bei laufender Sitzung Meldung und Eskalation |
| `SPEC-073` | `SESSION_UNAUTHORIZED` | Beobachtete Sitzung ohne Zulassung von PAM oder mit abweichender Identität, Ressource oder abweichendem Zielkonto | Meldung und Eskalation; Beenden nach der Regel oder auf Anordnung |
| `SPEC-074` | `SESSION_MISSING` | Laufende Sitzung ist nicht mehr beobachtbar, ihr Ende nicht belegt | Keine neue Sitzung; Exposition bleibt, Eskalation |
| `SPEC-075` | `WORKLOAD_UNKNOWN` | Verbraucher einer vorgelegten Wechselregel ist der Anwendung nicht bekannt (`SPEC-063`) | Freigabe abgewiesen |
| `SPEC-076` | `SESSION_OBSERVATION_LOST` | Letztes vollständiges `observe` ist zu alt (LH-FA-08.a) | Keine neue Zulassung; laufende Sitzungen sind unbekannte Exposition; Eskalation |
| `SPEC-080` | `EMERGENCY_DENIED` | Keine geltende Notfallregel für Person, Weg oder Anmeldung (LH-FA-09.a) | Kein Zugang; Abweisung wird festgehalten |
| `SPEC-081` | `EMERGENCY_PATH_NOT_READY` | Notfallweg in Nutzung oder noch nicht wiederhergestellt | Kein Zugang über diesen Weg; Meldung |
| `SPEC-082` | `EMERGENCY_EVIDENCE_LOST` | Weder Audit noch Ersatznachweis nehmen ein Ereignis an | Notfall beginnt nicht oder endet; Eskalation |
| `SPEC-083` | `EMERGENCY_REVIEW_OVERDUE` | Nachträgliche Prüfung fehlt nach Ablauf der Frist | Eskalation; gilt nicht als gerechtfertigt |
| `SPEC-084` | `EMERGENCY_TEST_FAILED` | Prüfung eines Notfallwegs gescheitert oder überfällig | Meldung und Eskalation |
| `SPEC-092` | `ACCESS_REQUEST_DENIED` | Keine geltende Vorgabe deckt den Antrag, oder Zweck, Anmeldung, Vertretung, Höchstdauer, Pause oder Zustimmung des Empfängers genügen nicht (LH-FA-03.a) | Kein Antrag oder keine Genehmigung |
| `SPEC-093` | `ACCESS_POLICY_CONFLICT` | Zutreffende Vorgaben lassen sich nicht zugleich erfüllen (LH-FA-02.a) | Kein Antrag und kein neuer Grant; Meldung |
| `SPEC-094` | `ACCESS_REQUEST_STALE` | Vorgabe oder Abbildung hat sich während des Antrags geändert | Antrag endet; neuer Antrag nötig |
| `SPEC-095` | `GROUP_MEMBERSHIP_UNREADABLE` | Mitgliedschaft einer Gruppe nicht lesbar (`SPEC-091`) | Kein neuer Grant und keine Freigabe einer Vorgabe oder Abbildung; Eskalation |
| `SPEC-096` | `GRANT_MAPPING_TOO_BROAD` | Technische Rolle verschafft mehr, als der Grant erfasst, auch nach einer Erweiterung im Ziel (LH-FA-05.a) | Abbildung abgewiesen; Rolle wird nicht vergeben, solange sie mehr verschafft als die Fassung der Abbildung, die Antrag, Grant oder Notfallregel nennt; Eskalation |
| `SPEC-099` | `REVIEW_OVERDUE` | Überprüfung ohne Entscheidung abgelaufen, oder das Objekt ruht nach einer Überprüfung (LH-FA-15.a) | Folge nach Plan; unter einem ruhenden Objekt nichts Neues; Eskalation |
| `SPEC-100` | `REVIEW_STALE` | Objekt hat sich seit der Anzeige geändert | Entscheidung zählt nicht; Objekt neu ansehen |
| `SPEC-104` | `GRANT_NOT_READY` | Nicht jeder Teil des Grants ist bestätigt (LH-FA-04.a) | Keine Nutzung |
| `SPEC-105` | `REVOCATION_INCOMPLETE` | Entzug nach `maxRevocationTime` nicht vollständig belegt (LH-FA-10.a) | Verbleibende Exposition; Eskalation; Maßnahmen laufen weiter |
| `SPEC-106` | `DEMAND_CONFLICT` | Bedarfe mehrerer Grants an einer Ressource sind unvereinbar (LH-FA-11.a) | Kein neuer Grant; bestehende unverändert |
| `SPEC-107` | `ACCESS_BLOCKED` | Zugangssperre für Person, Workload oder Ressource (LH-FA-10.a) | Grants enden; keine Anträge, Handlungen oder Freigaben |
| `SPEC-111` | `AUDIT_UNAVAILABLE` | Nachweis und Ereignis lassen sich nicht dauerhaft speichern (LH-FA-16.a) | Nur Schutzmaßnahmen und Notfälle, bis alles nachgeholt ist; danach bis zum Schließen jeder Lücke nichts Neues, was Zugang ermöglicht, außer Notfällen; Eskalation |
| `SPEC-112` | `EVIDENCE_INVALID` | Nachweis fehlt oder weicht vom Ereignis ab (LH-FA-16.a) | Vorgang gilt als nicht belegt; Eskalation; zwei Personen schließen den Befund |
| `SPEC-113` | `EVIDENCE_IMMUTABLE` | Ändern oder vorzeitiges Löschen eines Nachweises verlangt (LH-FA-16.a) | Abgewiesen und festgehalten |
| `SPEC-114` | `ESCALATION_NOT_CONFIGURED` | Kein Empfänger für Eskalationen im Mandanten (LH-FA-16.a) | Kein neuer Grant und keine Freigabe von Regel oder Bindung; Bestehendes und Notfälle laufen |
| `SPEC-118` | `RESTORE_UNDECLARED` | Das Wiederherstellungsprotokoll kennt Einträge, die der eigene Stand nicht vergeben hat (LH-FA-17.a) | Freigabesperre; nichts Neues, auch kein Notfall; offene Vorgänge ruhen außer Schutzmaßnahmen; Eskalation, bis der Restore angegeben ist |
| `SPEC-119` | `RECOVERY_LOG_UNAVAILABLE` | Protokoll nicht angebunden, oder letzte Marke älter als `maxRecoveryLogDelay` (LH-FA-17.a) | Nichts Neues außer Schutzmaßnahmen und Notfällen; Eskalation |
| `SPEC-120` | `RECOVERY_LOG_INVALID` | Protokoll zurückgesetzt oder verändert (LH-FA-17.a) | Nichts Neues außer Schutzmaßnahmen und Notfällen, bis zwei Personen bestätigen und PAM neu eingetragen hat |
| `SPEC-121` | `RECOVERY_CHECK_PENDING` | Vergleich nach dem Start steht aus (LH-FA-17.a) | Ursache in der BLF; Erweiterungen warten, Entzüge laufen |
| `SPEC-125` | `EFFECTIVE_RIGHTS_EXCESSIVE` | Empfänger darf im Ziel mehr als genehmigt (LH-FA-05.a) | Mit `RIGHTS_BOUNDED` kein Grant; sonst Befund |
| `SPEC-126` | `EFFECTIVE_RIGHTS_UNPROVEN` | Effektive Rechte nicht vollständig lesbar (LH-FA-05.a) | Mit `RIGHTS_BOUNDED` kein Grant; sonst Anzeige |
| `SPEC-127` | `TARGET_ACCOUNT_AMBIGUOUS` | Kein oder mehr als ein Konto des Empfängers im Ziel (LH-FA-05.a) | Kein Grant |
| `SPEC-128` | `TARGET_ACCOUNT_UNREADABLE` | Zuordnung der Konten nicht lesbar (LH-FA-05.a) | Kein Grant |
| `SPEC-129` | `INVENTORY_OVERDUE` | Kein vollständiger Bestandslauf in `maxInventoryAge` (LH-FA-14.a) | Eskalation; kein neuer Grant mit `RIGHTS_BOUNDED` |
| `SPEC-132` | `PREREQUISITE_UNCONFIRMED` | Eine Voraussetzung außerhalb von PAM ist nicht oder nicht mehr aktuell bestätigt (LH-FA-19.a) | nicht bereit; keine neue Herausgabe oder Zulassung |
| `SPEC-133` | `PREREQUISITE_LOST` | Eine bestätigte Voraussetzung besteht nachweislich nicht mehr | Bereitmeldung zurücknehmen; Maßnahme nach `onLost`; Eskalation |
| `SPEC-134` | `PREREQUISITE_NOT_RELEASED` | Das Ende einer Voraussetzung ist nach `maxRevocationTime` nicht belegt | Eskalation; Entzug bleibt ausstehend |
| `SPEC-137` | `RESOURCE_NOT_REGISTERED` | Vorgabe, Abbildung, Regel oder Antrag nennt eine nicht registrierte Ressource (LH-FA-01.a) | abgewiesen |
| `SPEC-138` | `RESOURCE_IDENTITY_AMBIGUOUS` | Mehrere Objekte zum Schlüssel, oder eine andere nicht beendete Registrierung in Bindung und Klasse trägt die Kennung | nicht registriert; kein Zugang |
| `SPEC-139` | `RESOURCE_IDENTITY_UNVERIFIED` | Stabile Kennung nie lesbar | kein Schreiben; bei einem Konto keine Herausgabe |
| `SPEC-140` | `RESOURCE_IDENTITY_CHANGED` | Ressource trägt eine andere Kennung als registriert oder fehlt | nichts Neues; Eskalation; Entscheidung durch zwei Personen |
| `SPEC-141` | `SUBJECT_PROOF_INVALID` | Kontext unvollständig, abgelaufen oder ungültig (LH-FA-01.a) | abgewiesen, ohne Aufruf des Ziels |
| `SPEC-165` | `OPERATING_LIMIT_EXCEEDED` | Messwert über einer Betriebsgrenze (LH-QA-10.a) | Eskalation im Mandanten, bei Grenzen der Installation Meldung an die Anwendung; nichts wird gesperrt |

### SPEC-145 — Logeinträge

PAM schreibt sie über `ObservabilityPort` (`open-iam:SPEC-455`). `message` ist ein fester Text ohne Werte.

| Feld | Inhalt | Wann |
|---|---|---|
| `correlation_id` | Korrelation des Aufrufs oder der Arbeit | immer |
| `tenant_id` | Mandant | wenn der Vorgang einen hat |
| `operation`, `result` | Name des Vorgangs und sein Ausgang | immer |
| `duration_ms` | Dauer | bei abgeschlossenen Vorgängen |
| `code` | Fehlercode | bei Abweisung und Fehler |
| `binding_id`, `grant_id`, `operation_id` | Kennungen von PAM | soweit betroffen |
| `connector_id`, `connector_version` | Adapter | bei Einbindung und Aufruf eines Adapters |
| `error` | Typ einer Ausnahme, nie ihr Text | bei einer Ausnahme |

- **Stufen:** `ERROR` für eine Störung, die ohne Eingriff niemand behebt, `WARN` für Abweisung, Wiederholung und
  Eskalation, `INFO` für Start, Freigabe einer Bindung und Ende eines Bestandslaufs, `DEBUG` für den Rest.
- Andere Felder gibt es nicht. Was nie darin steht, sagt LH-QA-09.a.

## 5. Metriken und Tracing-Felder

Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).

PAM liefert Metriken und Spans über `ObservabilityPort` (`open-iam:SPEC-455`); den Adapter dazu bindet die Anwendung.
Ohne ihn entfallen beide, und Logeinträge gehen an `System.Logger`. Am Verhalten von PAM ändert das nichts, auch nicht,
wenn der Empfänger ausfällt. Eigene Namen beginnen mit `pam.`, nie mit `blf.` oder `iam.`.

Metriken nennen weder Mandant noch Person noch eine Kennung; je Mandant zeigt die Werte die Betriebssicht (`SPEC-143`).
Jedes Merkmal hat eine feste Menge von Werten.

| ID | Metrik | Bedeutung | Merkmale |
|---|---|---|---|
| `SPEC-148` | `pam.exposure.open` | Zahl offener verbleibender Expositionen (LH-FA-10.a) | `measure` |
| `SPEC-149` | `pam.exposure.oldest_age` | Alter der ältesten davon in Sekunden | `measure` |
| `SPEC-150` | `pam.revocation.start_delay` | Verteilung der Zeit bis zur ersten Maßnahme in Sekunden | – |
| `SPEC-151` | `pam.revocation.duration` | Verteilung der Zeit bis zum belegten Entzug in Sekunden | `cause` |
| `SPEC-152` | `pam.grant.active` | Zahl laufender Grants | – |
| `SPEC-153` | `pam.operation.open` | Zahl offener Vorgänge | `kind` |
| `SPEC-154` | `pam.operation.oldest_age` | Alter des ältesten offenen Vorgangs in Sekunden | `kind` |
| `SPEC-155` | `pam.operation.count` | Zahl abgeschlossener Vorgänge | `operation`, `result`, `code` |
| `SPEC-156` | `pam.request.duration` | Verteilung der Antwortzeit in Sekunden, wie bei `maxResponseTime` | `operation`, `result` |
| `SPEC-157` | `pam.escalation.open` | Zahl offener Meldungen | `state` |
| `SPEC-158` | `pam.escalation.undelivered` | Zahl der Meldungen, die keinen Empfänger erreicht haben | – |
| `SPEC-159` | `pam.evidence.pending` | Zahl noch nicht gesicherter Nachweise und offener Lücken (LH-FA-16.a) | `kind` |
| `SPEC-160` | `pam.binding.held` | Zahl der Bindungen mit Freigabesperre | `code` |
| `SPEC-161` | `pam.emergency.active` | Zahl laufender Notfallzugänge, auch noch nicht aufgeräumter | – |
| `SPEC-162` | `pam.limit.exceeded` | Zahl der Gegenstände über einer Betriebsgrenze (LH-QA-10.a) | `limit` |
| `SPEC-163` | `pam.reading.age` | Zeit seit der letzten Ermittlung der Momentwerte in Sekunden | – |
| `SPEC-164` | `pam.reading.tenants_failed` | Zahl der Mandanten, deren Stand die letzte Ermittlung nicht lesen konnte | – |

- **Werte der Merkmale:** `measure` ist `kind` einer Maßnahme (`SPEC-102`) oder `NONE` für eine Exposition ohne
  Maßnahme, `cause` ein `GrantEndReason` (`SPEC-090`), `state` der Zustand der Meldung (`SPEC-110`), `limit` der Name
  der Grenze, `code` ein Fehlercode oder leer. `kind` ist bei Vorgängen `OperationKind` (`SPEC-143`), bei Nachweisen
  `MISSING_EVENT`, `UNSECURED` oder `GAP`. `operation` und `result` sind feste Namen des Kerns.
- **Momentwerte** sind alle Zahlen und Alter außer `SPEC-155`, das ein Zähler ist. PAM ermittelt sie mindestens einmal
  je Minute über alle aktiven Mandanten; ein Abruf liest nur das letzte Ergebnis, und Alter zählen bis dahin weiter.
  Kann PAM einen Mandanten nicht lesen, geht sein letzter Stand ein. Vor der ersten Ermittlung liefert PAM keinen Wert,
  nie 0.
- **Mehrere Prozesse** melden denselben Bestand; Momentwerte werden deshalb nicht über Prozesse summiert. Verteilungen
  und Zähler meldet nur der Prozess, der den Vorgang ausführt, nach dem Commit.

**Spans** (`SPEC-147`): Je Aufruf der Anwendung, je Aufruf eines Adapters und je Durchlauf zeitgesteuerter Arbeit
entsteht ein Span `pam.<vorgang>` mit `correlation_id`, `tenant_id`, `operation` und `result`. Er gehört zum laufenden
Trace des Aufrufers, sonst beginnt er einen neuen. Für Inhalte gilt LH-QA-09.a.

## 6. Externe Verträge

| ID | System | Version | Vertrag |
|---|---|---|---|
| `SPEC-017` | `blf-provisioning-api`, `blf-api` | open-iam `061dc64fe` | `open-iam:SPEC-674` bis `open-iam:SPEC-682`, `open-iam:SPEC-042`, `open-iam:SPEC-095`, `open-iam:SPEC-119`, `open-iam:SPEC-123`, `open-iam:SPEC-164`, `open-iam:SPEC-202`, `open-iam:SPEC-267`, `open-iam:SPEC-276`, `open-iam:SPEC-277`, `open-iam:SPEC-293`, `open-iam:SPEC-357`, `open-iam:SPEC-428`, `open-iam:SPEC-443`, `open-iam:SPEC-446`, `open-iam:SPEC-455`, `open-iam:SPEC-481`, `open-iam:SPEC-482`, `open-iam:SPEC-547`, `open-iam:SPEC-1005`, `open-iam:SPEC-1008` |

Der Stand ist der open-iam-Commit, gegen den diese Spezifikation geschrieben ist; Nummern und Abschnitte der zitierten
Kennungen gelten für ihn. Ein neuerer Stand wird vor Übernahme gegen alle `open-iam:`-Zitate dieser Datei gehalten. Ohne
kompatibles veröffentlichtes Artefakt führt PAM keinen Sollzustand produktiv aus (LH-RB-02).

**Noch nicht umgesetzt:** Der Vertrag ist an diesem Stand angenommen, die BLF setzt ihn noch nicht vollständig um. PAM
gibt deshalb keine Bindung frei, auch keine ohne BLF-Anteil, bevor das eingebundene Artefakt die Teile umsetzt, die sie
braucht, in jedem Fall die Zulassung des Adapters und, ohne BLF-Anteil, die Zielbindung ohne Klassen.

## 7. Festlegungen der Harness-Werkzeuge

Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).

Noch keine Festlegungen.

## 8. Historie

Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).

| Datum | Änderung |
|---|---|
| 2026-12-23 | Einbindung, Aktualisierung und Ablösung von Adaptern auf der BLF-Provisionierung |
| 2026-12-24 | Wechsel eines Credentials (LH-FA-07.a) |
| 2026-12-24 | Zeitgrenzen je Bindung und wiederhergestellte Mandanten nach open-iam `b883ad207` |
| 2026-12-24 | Angabe eines Restores und Vergleich der Stände vor der Zuordnung der Zugänge |
| 2026-12-24 | Transportabsicherung je Bindung und Senden nur innerhalb der Zeitgrenze nach open-iam `2764a9fac` |
| 2026-12-24 | Stilllegung mit Rest bei Begrenzungsfeldern und Prüfwert der SSH-Einträge nach open-iam `061dc64fe` |
| 2026-12-24 | Herausgabe eines Credentials (LH-FA-06.a) |
| 2026-12-24 | Vermittelte Sitzung (LH-FA-08.a) |
| 2026-12-24 | Notfallzugriff (LH-FA-09.a) |
| 2026-12-24 | Zugriffsvorgaben, Grant, Antrag und Genehmigung (LH-FA-02.a, LH-FA-03.a) |
| 2026-12-25 | Rezertifizierung (LH-FA-15.a) |
| 2026-12-25 | Bereitstellung, Entzug und Sollzustand (LH-FA-04.a, LH-FA-10.a, LH-FA-11.a) |
| 2026-12-25 | Audit und Betriebssteuerung (LH-FA-16.a) |
| 2026-12-25 | Neustart, Restore und Wiederherstellungsprotokoll (LH-FA-17.a) |
| 2026-12-25 | Effektive Rechte und Bestandsaufnahme (LH-FA-05.a, LH-FA-14.a) |
| 2026-12-25 | Komposition und gemeinsame Bereitmeldung (LH-FA-19.a) |
| 2026-12-25 | Ressourcen und Subjekte, Wege der Ausführung, Zielbindung und Fremdbestand (LH-FA-01.a, LH-FA-12.a, LH-FA-13.a) |
| 2026-12-25 | Zeitgrundlage, Veröffentlichung, Beobachtbarkeit, Betriebsgrenzen, Metriken, Übersicht der Qualitätsanforderungen (LH-QA-01 bis LH-QA-10, LH-RB-01 bis LH-RB-04) |
| 2026-12-25 | Widersprüche aus der Gesamtprüfung behoben (LH-FA-02.a, LH-FA-05.a, LH-FA-06.a, LH-FA-08.a, LH-FA-10.a, LH-FA-16.a, LH-FA-17.a, LH-FA-18.a, LH-FA-19.a) |
