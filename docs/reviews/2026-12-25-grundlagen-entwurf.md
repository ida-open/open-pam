# Review-Report: Entwurf zu Ressourcen, Ausführungswegen und Zielbindung — 2026-12-25

**Review-Art:** Plan und Spezifikation — Entwurf zu LH-FA-01, LH-FA-12 und LH-FA-13 in Spezifikation, Architektur und
[ADR-0001](../plan/adr/0001-modulschnitt.md), gegen Lastenheft, Entscheidungen des Users und die Hard Rules.

**Gegenstand** (Zweig `grundlagen-entwurf`, Basis `31fcee2`, uncommittet):

| Datei | SHA-256 |
|---|---|
| `docs/plan/adr/0001-modulschnitt.md` | `2d191409cf05ffb64f530b7b5fcadffd84ad1585f61eca84dcc1ccad99a233f5` |
| `docs/plan/adr/README.md` | `d37dd776127d7bcc7cab943763a7d89e5d3ce868d921bf70530d19c50b01d3ec` |
| `spec/architecture.md` | `cc75c5fcddf3575461fd6782c4ba0ee0d8cbd2c34d80e10e0d16ffb6514afdcb` |
| `spec/specification.md` | `a480b4d6f59412ae4ee8d89aa6dd8334a19baca413b8e85eee2a045e854fc504` |

Die Dateien waren zu Beginn und am Ende der Prüfung gleich.

**Skill:** `.harness/skills/reviewer.md` @ `eba9ee4` ·
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-25

> **Zitier-Form.** Dieser Report friert ein; was er zitiert, bewegt sich weiter. Ein `pfad`-Feld zitiert den Stand des
> Laufs; die Zeile ist Lesehilfe, der Anker ist das Zitat.

**Eingangs-Kontext:**

- Der Prüfauftrag mit den sechs Entscheidungen des Users, `git diff HEAD`, `AGENTS.md`, aus `spec/lastenheft.md`
  LH-FA-01, 12 und 13
- Aus der Spezifikation die neuen Abschnitte, dazu LH-FA-02.a, 03.a, 06.a, 07.a, 08.a, 09.a, 10.a, 15.a, 16.a, 17.a,
  18.a und 18.b, soweit sie Regeln, Kennungen, Entzüge, Übernahme, Kontext, Ausfall, Restore und Nachfolge betreffen;
  `SPEC-034`, 036, 043, 044, 053, 054, 065, 077, 087 bis 089, 103, 122 und 123
- Aus open-iam `SPEC-042` und `SPEC-547`, nur zum Vergleich
- Das Feld `verifizierbar` ist überall „nein“: Kein Gate prüft den Inhalt. Die Vorschläge verlangt der Auftrag.

---

## Entscheidungen des Users

| Nr. | Umsetzung |
|---|---|
| 1 | Umgesetzt; die Pflicht trifft auch, was noch nicht besteht (F-957) oder keine Ressource von PAM ist (F-958) |
| 2 | Bei der Herausgabe nicht wirksam (F-956); gilt auch für nur vorübergehend nicht lesbare Kennungen (F-955) |
| 3 | Umgesetzt; der Satz hält auch das Beenden an: F-954 |
| 4 | Umgesetzt; doppelte Bestätigung F-961, alte Entscheidungen F-962, Rückweg F-959 |
| 5 | Umgesetzt für Empfänger; trifft auch die Anwendung selbst: F-960; Verfahren nicht vergleichbar: F-964 |
| 6 | Genannt, aber ohne Lesung und ohne Feld im Antrag: F-965 |

## Lastenheft

| Anforderung | Ergebnis |
|---|---|
| LH-FA-01, Happy Path: Konto registrieren | Geht auf |
| LH-FA-01, Boundary: externe Kennung ändert sich | Geht auf; Rückweg fehlt teilweise: F-959 |
| LH-FA-01, Negative: Zuordnung mehrdeutig | Verletzt, weil die Verträge „mehrere“ nicht melden: F-955 |
| LH-FA-01, Boundary: Referenz eines anderen Subjekts | Geht auf; zwei Codes: F-967 |
| LH-FA-01, Boundary: Produktwechsel | Geht auf über `assetId` |
| LH-FA-01, Begriffe des fachlichen Modells | Alle zugeordnet |
| LH-FA-12, Happy Path und Boundary: verifizieren, kein falscher Erfolg | Gehen auf |
| LH-FA-12, Negative: Freigabe entzogen | Geht auf für Öffnendes; Entzüge F-954 |
| LH-FA-12, Boundary: unbekannte Credential-Ausgabe | Geht auf |
| LH-FA-12, Happy Path: Vertragsgrenze | Geht auf |
| LH-FA-13, alle vier Kriterien | Gehen auf; Entzüge F-954 |
| Erweiterung gegenüber dem Lastenheft | Keine |

## Prüfpunkte

| Punkt | Ergebnis |
|---|---|
| Vorgabe für `CLASS` | Kein Widerspruch: `SPEC-087` erfasst später angelegte; diese registriert PAM. Mehr als bisher wird nicht erfasst |
| Notfallregeln und Notfallzugang | Kein Widerspruch zu Entscheidung 3; `RELEASE_DYNAMIC` und `ExternalPath` in F-958 |
| Neubewertung (LH-FA-02.a) | Kein Widerspruch: Die Liste, was zählt, nennt die Registrierung nicht; `CHANGED` beendet also nichts |
| `CREDENTIAL_IDENTITY_MISMATCH` | Passt zu `CHANGED`; das alte Credential endet nach LH-FA-07.a |
| Ersetzte Ressource, Verlorene Kennung | F-959, F-961 |
| Vertretung | Kein Widerspruch: `representedPersonId` ist durchgereicht, Herausgabe und Sitzung verlangen den Empfänger selbst |
| Personen ohne `proof` | Zulässig; dem Nachweis fehlt dann ein Verweis: F-964 |
| Rezertifizierung | Kein Mangel: Eine Registrierung gibt keinen Zugang; überprüft werden Vorgaben und Regeln |
| Ausfall des Audits | Kein Widerspruch: Registrieren und Entscheiden warten, Entzüge laufen |
| Wiederherstellungsprotokoll und Restore | Kein Eintrag nötig: PAM liest neu; eine nach der Sicherung getroffene Entscheidung wird nur neu verlangt |
| Nachfolge | Geht auf: Nach LH-FA-18.b wechselt dabei kein Wert mit `IDENTIFYING` |
| Architektur | Kein Zyklus, Ablauf geht auf; F-968 |
| ADR und Index | Keine neue Kante nötig; Index und Bezug nennen LH-FA-01 |

## Findings — HIGH

Beide sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-954 | HIGH | **Fehler.** Drei neue Sätze gelten für jeden Aufruf, der im Ziel schreibt, und halten damit auch das Beenden an. LH-FA-13.a verlangt vor jedem Schreiben eine Bindung ohne Sperre. LH-FA-12.a verlangt vor jedem Aufruf, dass Grant und Sperren noch zulassen. LH-FA-01.a sagt bei `CHANGED` „PAM schreibt nicht“. Die Einzelabschnitte sagen das Gegenteil: Entzüge, schützende Wechsel, `revoke` und das Beenden von Sitzungen laufen gerade nach dem Ende des Grants und unter einer Freigabesperre. Fall: Ein Grant wird wegen eines Verdachts widerrufen, die Bindung trägt eine Freigabesperre. Nach LH-FA-12.a gilt der Grant nicht mehr, nach LH-FA-13.a ist die Bindung gesperrt; `revoke` beginnt nicht, und die Lease bleibt nutzbar. | `LH-FA-10`; `LH-FA-12`; LH-FA-06.a, LH-FA-07.a und LH-FA-18.a, Schritt 8 | `spec/specification.md` · „Grant oder Regel, Bindung, Sperren, Zeit und Grenzen des Ziels gelten noch; sonst“ (Z. 1671); „Ist sie freigegeben, ohne Sperre, und gehört sie zum Mandanten?“ (Z. 1697); „Nichts Neues entsteht, PAM schreibt nicht“ (Z. 76) | In LH-FA-12.a und LH-FA-13.a unterscheiden: Was Zugang herstellt oder erweitert, verlangt alle Prüfungen. Was ihn nur beendet oder einschränkt, verlangt weder einen geltenden Grant noch eine Bindung ohne Freigabesperre; es gilt der jeweilige Abschnitt. In LH-FA-01.a: „PAM schreibt nichts Erweiterndes“; das Beenden von Leases und Sitzungen läuft weiter. Wechsel und Entzüge am ersetzten Konto bleiben, wie sie dort geregelt sind (`CREDENTIAL_IDENTITY_MISMATCH`, „Ersetzte Ressource“). | Korrektheit |
| F-955 | HIGH | **Fehler.** Eine mehrdeutige oder nur gerade nicht lesbare Kennung führt zu `UNVERIFIED`, und damit sind Sitzungen möglich. PAM soll mehrere Objekte abweisen, erfährt aber nie davon: Die Vorschauabfrage meldet sie als `UNREADABLE`, `identify` kennt nur gefunden, fehlend und nicht lesbar. Entscheidung 2 meint außerdem Kennungen, die nie lesbar sind; der Text sagt nur „nicht lesbar“. Fall 1: Zu einem Schlüssel gibt es zwei Konten. PAM registriert mit `UNVERIFIED`, der Antrag wird genehmigt, und die Sitzung endet auf einem der beiden. Fall 2: Das Ziel antwortet beim Registrieren nicht. Die Ressource bleibt `UNVERIFIED`, obwohl der Adapter ihre Kennung lesen kann; eine spätere Ersetzung fällt nie auf. | `LH-FA-01`, Negative; Entscheidung 2 | `spec/specification.md` · „**Kennung nicht lesbar:** Die Registrierung ist zulässig und trägt“ (Z. 65); „mehrere Objekte, fehlt die Kennung oder sieht ihr Konto nicht alles“ (Z. 3810) | `UNVERIFIED` nur, wenn der Adapter für die Klasse keinen Weg zum Lesen anbietet. Sonst weist PAM die Registrierung bei `UNREADABLE` ab und nennt den Code; sie ist zu wiederholen. In `SPEC-036` und `SPEC-043` trägt `UNREADABLE` bei mehreren Objekten den Code `RESOURCE_IDENTITY_AMBIGUOUS`; bei der Rechteabfrage gilt dasselbe für zwei Konten mit demselben `resourceKey`. | Sicherheit |

## Findings — MEDIUM

Alle fünf sind Fehler.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-956 | MEDIUM | **Fehler.** Die Herausgabe bei nie lesbarer Kennung ist versprochen, aber nicht möglich. PAM gibt nur heraus, was es auch wechseln kann. Dafür ist `IDENTIFY` nachzuweisen, und ohne gelesene Kennung wird kein Konto aufgenommen. Fall: Ein Gerät zeigt keine stabile Kennung. Beide Personen sehen beim Freigeben, dass die Herausgabe trotzdem geht; jede Anforderung scheitert mit `CREDENTIAL_RELEASE_DENIED`. Die vermittelte Sitzung geht auf, wenn der Vermittler das Credential ohne PAM führt. | Entscheidung 2; LH-FA-06.a, „Verwaltetes Credential“; LH-FA-07.a, „Aufnahme eines Kontos“ | `spec/specification.md` · „Herausgabe eines vorhandenen Credentials und vermittelte Sitzung schon“ (Z. 66) | Frage 1 an den User. Mein Vorschlag: nur die Sitzung nennen, und zwar mit einem Credential, das PAM nicht verwaltet. | Korrektheit |
| F-957 | MEDIUM | **Fehler.** Eine Ressource, die PAM für einen Grant erst anlegt, kommt nicht zustande, und eine, die PAM danach selbst löscht, gilt als Störung. Fall 1: Eine Vorgabe und ein Antrag nennen ein Konto, das erst mit dem Grant entstehen soll. PAM weist beide mit `RESOURCE_NOT_REGISTERED` ab; registriert wird aber erst beim Anlegen. Fall 2: Die Klasse trägt `onLastDemand = REMOVE`. Nach jedem Grant löscht PAM das Konto. Die Registrierung ist dann `ABSENT`, PAM eskaliert, und vor dem nächsten Grant müssen zwei Personen entscheiden. Zugang auf Zeit mit eigenem Konto ist so nicht benutzbar. | `LH-FA-01`: Konten bedarfsbezogen erzeugt; `LH-FA-04`; LH-FA-18.a, „Letzter Bedarf“ | `spec/specification.md` · „Vorgaben, Abbildungen und Regeln erfassen nur registrierte Ressourcen“ (Z. 50); „Ist das Objekt gar nicht mehr vorhanden, ist sie `ABSENT`; es gilt dasselbe“ (Z. 84) | Eine Ressource, die PAM über die BLF anlegen soll, dürfen Vorgabe, Abbildung, Regel und Antrag vorher nennen; wer freigibt, sieht, dass sie noch nicht besteht. PAM registriert sie nach verifizierter Anlage. Hat PAM sie selbst gelöscht und das nachgelesen, endet die Registrierung ohne Eskalation; eine neue Anlage ist eine neue Registrierung mit derselben `assetId`. Alles andere Fehlen bleibt `ABSENT`. Dazu Frage 2. | Korrektheit |
| F-958 | MEDIUM | **Fehler.** Für Rollen und Konten, die keine Ressource von PAM sind, passt die Registrierungspflicht nicht zu den Regeln. Eine Herausgaberegel für dynamische Credentials nennt Rollen des Credential-Dienstes, eine Sitzungsregel darf ein Zielkonto nur mit Namen nennen, ebenso eine Abbildung mit `target` und `accountName`. Fall: Die Rolle eines Credential-Dienstes hat keine lesbare Kennung. Muss sie registriert sein, ist sie `UNVERIFIED`, und weil `issue` ein Konto anlegt, ist das ein schreibender Zugriff und gesperrt; dynamische Credentials gibt es dann nicht. Muss sie es nicht, ist der Satz falsch, und PAM weist die Regel nach §4 trotzdem ab. | `LH-FA-06`; `SPEC-053`, `SPEC-065`, `SPEC-088` | `spec/specification.md` · „Vorgaben, Abbildungen und Regeln erfassen nur registrierte Ressourcen“ (Z. 50); „Ist es dort keine, bleibt das Feld leer, und wer freigibt,“ (Z. 5025) | Die Pflicht gilt für jede Angabe als `ResourceRef` oder `resourceKey`, also für die Ressource des Grants und jedes Konto, das dort als Ressource genannt ist. Rollen eines Credential-Dienstes, Zielkonten nur mit Namen und technische Rollen in `target`, die PAM nicht als Ressource führt, brauchen keine; ihre Regeln zeigen das wie bisher. `issue` misst PAM an der Umgebung (`SPEC-002`), nicht an der Kennung. | Korrektheit |
| F-959 | MEDIUM | **Fehler.** Trägt die Ressource wieder die registrierte Kennung, führt kein Weg aus `CHANGED` oder `ABSENT` zurück, und bei „Verlorene Kennung“ ist der genannte Weg nicht möglich. LH-FA-01.a verweist für jede Ressource der BLF auf „Ersetzte Ressource“; für Klassen, deren Kennung in einem Feld steht, sind Aufgeben und Übernahme aber ausgeschlossen. Fall: Jemand leert das Feld mit der Kennung. Eine berechtigte Person trägt den Wert wieder ein, und die BLF führt die Ressource wieder als eigene. In PAM bleibt sie `CHANGED`; eine neue Kennung, die zwei Personen bestätigen könnten, gibt es nicht, und neuer Zugang bleibt gesperrt. | `LH-FA-01`, Boundary; LH-FA-18.a, „Verlorene Kennung“ | `spec/specification.md` · „Für eine Ressource, die die BLF führt, gilt „Ersetzte Ressource“, für ein verwaltetes Credential“ (Z. 79); „Aufgeben der Zuordnung und Übernahme sind für eine solche Klasse nicht möglich“ (Z. 2993) | Auch „Verlorene Kennung“ nennen. Zeigt die BLF nach dem Eintragen wieder eine eigene Ressource, ist die Registrierung wieder `VERIFIED`. Für den allgemeinen Fall Frage 3. | Korrektheit |
| F-960 | MEDIUM | **Fehler.** Die Anwendung selbst handelt an mehreren Stellen unter ihrer technischen Identität, etwa beim Setzen einer Zugangssperre und beim Übergeben eines Prüfergebnisses. Jeder Aufruf ohne Person ist nach `SPEC-135` aber ein technischer Dienst und braucht `proof` mit Ende. Ruft die Anwendung PAM im selben Prozess, bildet sie nach `open-iam:SPEC-547` einen Kontext ohne `proof`. Fall: Das Angriffserkennungssystem meldet der Anwendung ein kompromittiertes Konto, und sie will sofort sperren. PAM weist mit `SUBJECT_PROOF_INVALID` ab. | `LH-FA-10`; `SPEC-103`, `SPEC-115`; Entscheidung 5 meint Dienste als Empfänger | `spec/specification.md` · „Bei einem technischen Dienst sind `proof` und `validUntil` Pflicht“ (Z. 5940) | Die Pflicht gilt für jeden Dienst, der Empfänger ist oder für sich etwas anfordert. Für die Anwendung selbst nennt die Komposition genau eine technische Identität (`PrincipalRef`). Mit ihr sind ohne `proof` nur die Aufrufe zulässig, die der Text der Anwendung ausdrücklich zuweist; sie geben keinen Zugang. | Korrektheit |

## Findings — LOW

Sechs sind Fehler, F-965 ist eine Ergänzung.

| ID | Kategorie | Befund und Fall | Quelle | Pfad | Vorschlag | Klasse |
|---|---|---|---|---|---|---|
| F-961 | LOW | **Fehler.** Über dieselbe Kennung entscheiden zwei Personen zweimal: erst bei der Übernahme oder mit der neuen Fassung der Wechselregel, danach noch einmal für die Registrierung. Besteht kein Bedarf mehr, übernimmt PAM die neue Ressource gar nicht; „erst danach“ tritt dann nie ein, und die Registrierung bleibt `CHANGED`. | Entscheidung 4; LH-FA-18.a, „Ersetzte Ressource“ | `spec/specification.md` · „Erst danach oder ohne beides bestätigen zwei verschiedene, nicht begünstigte Personen die neue“ (Z. 80) | Die Freigabe der Übernahme oder der neuen Fassung, die die Kennung zeigt, zählt zugleich als Entscheidung zur Registrierung. Ohne Bedarf oder ohne beides entscheiden zwei Personen eigens. | Konsistenz |
| F-962 | LOW | **Fehler.** Beendete Registrierungen und alte Entscheidungen zählen dem Wortlaut nach weiter. Fall 1: Eine Registrierung ist beendet; dieselbe Ressource lässt sich nie wieder registrieren, weil „eine andere Registrierung“ ihre Kennung schon trägt. Ebenso belegt sie den einen Platz je `assetId`. Fall 2: Zu Kennung B gibt es aus einem früheren Wechsel eine einzelne Stimme `SAME`. Beim nächsten Wechsel nach B genügt eine einzige neue. | Entscheidung 4 | `spec/specification.md` · „trägt eine andere Registrierung derselben Bindung und Klasse schon diese Kennung“ (Z. 57); „Eine Entscheidung wirkt, wenn zwei verschiedene Personen“ (Z. 5964) | An beiden Stellen und in `SPEC-138` „nicht beendete“ ergänzen. Entscheidungen zählen nur, wenn sie nach dem Feststellen der jetzigen Abweichung getroffen sind; dafür hält PAM dessen Zeitpunkt fest. | Korrektheit |
| F-963 | LOW | **Fehler.** Herkunft und Wechsel der Lesung sind lückenhaft. Die Rechteabfrage liefert eine stabile Kennung nur für Klassen in `stableAccountKeys`, sonst womöglich einen Namen. Wechselt die Quelle, etwa durch eine Übernahme, kann dieselbe Kennung anders geschrieben sein und als `CHANGED` gelten. Von `UNVERIFIED` nach `VERIFIED` führt kein Weg, etwa wenn eine neue Adapterversion die Kennung lesen kann. | `LH-FA-01`: stabile Kennungen; `SPEC-122` | `spec/specification.md` · „Vorschauabfrage (`SPEC-036`), die Rechteabfrage (`SPEC-123`) oder `identify`“ (Z. 55) | Die Rechteabfrage nur für Klassen in `stableAccountKeys`. PAM vergleicht nur Lesungen derselben Quelle; bei einem Wechsel liest es unmittelbar vorher mit der alten und danach mit der neuen. Bei `UNVERIFIED` hält PAM die erste gelungene Lesung fest wie beim Registrieren und zeigt sie an. | Präzision |
| F-964 | LOW | **Fehler.** Der Kontext lässt offen, was PAM vergleicht. PAM soll einen Dienst abweisen, dessen Verfahren die Vorgabe nicht zulässt; `authentication` in `SPEC-087` gilt aber nur für Personen, „bei einem Workload tritt sein Nachweis an ihre Stelle“. `authenticatedAt` steht doppelt, im Kontext und in `SecurityContext`. Ohne `proof` gibt es auch keine `evidenceRef`, und im Audit einer Handlung stünde nichts über die Anmeldung. | `LH-FA-01`; `LH-FA-16`; `open-iam:SPEC-042` | `spec/specification.md` · „mit einem Verfahren, das die Vorgabe nicht zulässt, lehnt PAM ab“ (Z. 100); „speichert ihn nicht; Nachweise nennen nur `evidenceRef`“ (Z. 5943) | In `SPEC-087` sagen, dass `method` bei einem Workload das Nachweisprofil aus `proof` ist. Sein Alter zählt ab dem Prüfzeitpunkt. `authenticatedAt` gleich dem Wert in `SecurityContext`, sonst ungültig, oder das Feld streichen. Nachweise nennen Verfahren und Zeitpunkt, dazu `evidenceRef`, wenn es sie gibt. | Präzision |
| F-965 | LOW | **Ergänzung.** Zu weite Rechte des Adapterkontos sollen beide Personen beim Freigeben sehen. Kein Vertrag liest sie, und der Freigabeantrag hat kein Feld dafür. Fall: Das Konto ist im Ziel Administrator, die Bindung erfasst nur eine Klasse. PAM kann höchstens „nicht lesbar“ zeigen, und ob es das gezeigt hat, steht nirgends. | Entscheidung 6; `LH-FA-13`: technische Rechte | `spec/specification.md` · „Reichen sie weiter oder kann PAM das nicht lesen, sehen es beide Personen beim Freigeben“ (Z. 1716) | In `ApprovalContent` das Ergebnis halten: „innerhalb“, „reicht weiter“ mit den Rechten oder „nicht feststellbar“. Quelle ist die Umgebungsabfrage, wenn der Adapter sein eigenes Konto prüfen kann. Ohne das ist es „nicht feststellbar“. | Vollständigkeit |
| F-966 | LOW | **Fehler.** Zwei Aussagen in LH-FA-12.a sagen mehr zu als die Einzelabschnitte. Die Herausgabe läuft nicht immer ohne Aufruf des Ziels: Ist der letzte `check` älter als `maxCheckAge`, prüft PAM vorher am Ziel. Der Sollzustand steht nicht immer in derselben Transaktion: Bei ausgefallenem Audit merkt PAM ihn vor (`PendingRecording`). | LH-FA-06.a; LH-FA-16.a, „Ausfall“, Nr. 3 | `spec/specification.md` · „`PAM`, ohne Aufruf des Ziels“ (Z. 1656); „PAM leitet den Sollzustand ab und zeichnet ihn in derselben Transaktion auf“ (Z. 1662) | „`PAM`, ohne Änderung im Ziel“; beim zweiten Satz die Ausnahme mit Verweis auf LH-FA-16.a nennen. | Konsistenz |
| F-967 | LOW | **Fehler.** Für denselben Fall gelten zwei Codes. Fordert jemand anderes als der Empfänger an oder ist der Nachweis abgelaufen, sagt LH-FA-01.a `SUBJECT_PROOF_INVALID`, LH-FA-06.a `CREDENTIAL_RELEASE_DENIED` und LH-FA-08.a `SESSION_DENIED`. Die Anwendung kann nicht einheitlich reagieren. | `LH-FA-06`; `LH-FA-08` | `spec/specification.md` · „Passt der Kontext nicht zum Empfänger des Grants, ist das `SUBJECT_PROOF_INVALID`,“ (Z. 96) | Trennen: `SUBJECT_PROOF_INVALID`, wenn der Kontext selbst unvollständig, abgelaufen oder ungültig ist. Passt ein gültiger nicht zum Grant, gilt der Code des Abschnitts. Beide Seiten und `SPEC-141` angleichen. | Konsistenz |

## Findings — INFO

| ID | Kategorie | Hinweis | Quelle | Pfad | Klasse |
|---|---|---|---|---|---|
| F-968 | INFO | Die Architektur sagt, Laufendes bleibe, bis zwei Personen entschieden haben. Nach der Spezifikation bleibt es bis zu seinem Ende oder Widerruf; nur die Feststellung „andere Ressource“ beendet es früher. | Entscheidung 3 | `spec/architecture.md` · „Laufendes bleibt, bis zwei nicht begünstigte Personen entschieden haben“ (Z. 665) | Konsistenz |

## Fragen an den User

1. **Soll PAM ein Credential auch herausgeben, wenn es die Kennung des Kontos nie lesen kann? (F-956)** Dann könnte PAM
   das Passwort danach nicht wechseln, und wer es kennt, behält den Zugang. Mein Vorschlag: nein. In diesem Fall ist nur
   die vermittelte Sitzung möglich, bei der niemand das Passwort sieht. Der Preis: Geräte ohne lesbare Kennung und ohne
   Vermittler bleiben außerhalb von PAM.
2. **Braucht es zwei Personen, wenn PAM ein Konto selbst gelöscht hat und es für den nächsten Zugang neu anlegt?
   (F-957)** Mein Vorschlag: nein, denn PAM weiß dann sicher, dass es ein neues ist. Für jedes andere Fehlen oder
   Ersetzen bleiben zwei Personen nötig.
3. **Zeigt eine Ressource wieder genau die registrierte Kennung, darf PAM sie dann selbst wieder zulassen? (F-959)**
   Mein Vorschlag: ja, wenn das Ziel die Kennung selbst vergibt, mit Meldung. Steht die Kennung in einem Feld, das
   jemand ändern kann, nur nach „Verlorene Kennung“ oder sonst mit zwei Personen.

## Nicht geprüft

- Stände von open-iam nach `061dc64fe` im Einzelnen; ein Build. Die DoD (Frage des Verifiers).

## Summary

| Kategorie | Anzahl | davon Fehler | davon Ergänzungen |
|---|---|---|---|
| HIGH | 2 | 2 | 0 |
| MEDIUM | 5 | 5 | 0 |
| LOW | 7 | 6 | 1 |
| INFO | 1 | – | – |

## Verdikt

Die Begriffe sind vollständig zugeordnet, und die Zusammenfassungen treffen die Einzelabschnitte bis auf F-954 und
F-966. Vor dem Merge zu beheben sind HIGH und MEDIUM. Am wichtigsten sind F-954 (die allgemeinen Prüfungen halten auch
Entzüge an) und F-955 (eine mehrdeutige Kennung führt zu Zugang). F-956, F-957 und F-959 brauchen vorher Antworten des
Users. Danach ist eine Zweitprüfung nötig.
